# PowerContext Server

[PowerContext](https://github.com/oceanbase/powercontext) 是 OceanBase 开源的 AI 记忆与上下文运行时，这里用 Docker 自托管。

当前状态：v1.4.1，已配置 Embedding（宿主机 Ollama 的 `qwen3-embedding:0.6b`），支持全文、向量和混合检索；未配置 Generation 模型，不会自动从对话中提炼记忆，只做显式保存。

## 架构

```
Claude Code / CLI ──HTTPS──> Cloudflare ──> cloudflared (Tunnel)
                                              │
                                              └─> 127.0.0.1:18000 ──> 容器 :8000 ──> /data (SQLite)
                                                                         │
                                                                         └─> 172.31.0.1:11434 (宿主机 Ollama，Embedding)
```

- 容器只绑定宿主机 loopback，外部访问都走 Tunnel
- 鉴权：`POWERCONTEXT_SERVER_ACCESS_MODE=enforced`，静态 Bearer token，所有持有者共享一个管理员身份
- `/health/live` 和 `/health/ready` 无需鉴权，其余 API、MCP、Dashboard 都需要 token

## 目录结构

| 路径 | 说明 |
|---|---|
| `docker-compose.yml` | 从 `src/` 构建镜像并运行 |
| `src/` | git submodule，指向 `oceanbase/powercontext`，固定在发布 tag 的 commit |
| `.env` | Server 配置，含 token，已被 `.gitignore` 忽略，权限 600 |
| `~/powercontext-data` | 数据目录（SQLite 和调度状态），需由 UID 10001 所有 |

## 首次部署

```bash
cd ~/dockerfile
git submodule update --init --depth 1 powercontext/src

cd powercontext
sudo mkdir -p ~/powercontext-data
sudo chown 10001:10001 ~/powercontext-data
```

创建 `.env`（`umask 077` 后再写，避免 token 被其他用户读取）：

```bash
# compose 变量，用 PC_ 前缀避免被当成 Server 配置
PC_VERSION=1.4.1
PC_PORT=18000
PC_DATA_PATH=~/powercontext-data

POWERCONTEXT_SERVER_ACCESS_MODE=enforced
POWERCONTEXT_SERVER_AUTH_TOKEN=<openssl rand -hex 32 生成>
POWERCONTEXT_SERVER_PUBLIC_URL=https://context.example.com
POWERCONTEXT_SERVER_DASHBOARD_ENABLED=true
POWERCONTEXT_SERVER_MCP_ENABLED=true

# 信任 Docker 网关传来的 X-Forwarded-Proto，见下文「Dashboard 登录 403」
FORWARDED_ALLOW_IPS=172.31.0.1
```

启动并检查：

```bash
docker compose up -d --build
curl -s http://127.0.0.1:18000/health/ready
```

`status` 为 `ready` 即正常。没有配置 Generation 模型时，日志里的 `Inference capability notice` 是预期内的提示。

如果要启用 Embedding，最好在第一次启动之前就把下文「Embedding」一节的配置写进 `.env`。空库会直接按带向量的 schema 初始化，以后就不用做迁移。

Cloudflare 侧需要两处配置：

- `/etc/cloudflared/config.yml`（`~/.cloudflared/config.yml` 是它的软链接）在 404 兜底规则之前加入 `context.example.com -> http://localhost:18000`，然后 `sudo systemctl restart cloudflared`
- DNS 为该子域名添加 CNAME，指向 tunnel 的 `<tunnel-id>.cfargotunnel.com`，开启代理

## Embedding

Embedding 用宿主机上 Ollama 跑的 `qwen3-embedding:0.6b`，和 Nowledge Mem 内置的是同一个模型，1024 维，输出已经归一化。容器通过 compose 网络的网关 `172.31.0.1` 访问宿主机的 Ollama。

宿主机准备：

```bash
ollama pull qwen3-embedding:0.6b
```

Ollama 需要监听在容器能访问到的地址。这台机器在 `/etc/systemd/system/ollama.service.d/powercontext.conf` 里设置了：

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_KEEP_ALIVE=24h"
```

`.env` 中的配置：

```bash
POWERCONTEXT_SERVER_INFERENCE_EMBEDDING_MODEL=openai:qwen3-embedding:0.6b
POWERCONTEXT_SERVER_INFERENCE_EMBEDDING_PROFILE_ID=ollama-qwen3-embedding-0.6b-1024-unit
POWERCONTEXT_SERVER_INFERENCE_EMBEDDING_DIMENSION=1024
POWERCONTEXT_SERVER_INFERENCE_EMBEDDING_SEND_DIMENSIONS=false
POWERCONTEXT_SERVER_INFERENCE_EMBEDDING_BASE_URL=http://172.31.0.1:11434/v1
OPENAI_API_KEY=ollama    # Ollama 不校验，但 OpenAI provider 要求非空
```

- `MODEL` 是 Pydantic AI 的 `provider:model` 格式，第一个冒号前是 provider，后面的 `qwen3-embedding:0.6b` 整体是模型名
- `PROFILE_ID` 是这套向量配置的标识，存进数据库后就不能变。换模型、改维度或改归一化方式时，必须换一个新的 `PROFILE_ID`，并按下文「迁移到新的 Embedding 配置」重建向量
- 改了 `.env` 里的 Embedding 配置后直接重启，Server 会因为配置和库里的 profile 不一致而拒绝启动，这是预期内的保护

在容器里测试 Ollama 是否可用：

```bash
docker exec -i powercontext python - <<'EOF'
import json, urllib.request
body = {"model": "qwen3-embedding:0.6b", "input": ["测试"]}
req = urllib.request.Request("http://172.31.0.1:11434/v1/embeddings", json.dumps(body).encode(), {"Content-Type": "application/json"})
print(len(json.load(urllib.request.urlopen(req, timeout=120))["data"][0]["embedding"]))   # 应输出 1024
EOF
```

确认生效：`/health/ready` 的 `checks` 里有 `inference.embedding: ready`，`powercontext capabilities` 的 `Search modes` 包含 `vector, hybrid`。

注意：记账 bot 也用这个 Ollama。重建向量时 Ollama 会把 CPU 跑满，这段时间其他调用会变慢。

## 迁移到新的 Embedding 配置

从「没有 Embedding」改成「有 Embedding」，或者换 Embedding 模型，都不能在原库上直接改，要走「导出、建新库、恢复」的流程。归档里不包含向量和 embedding 配置，恢复到新库时会按新配置重新计算向量。

整个过程需要停服，记忆越多越久。1050 条记忆在纯 CPU 上重建向量大约 12 分钟。

下面的命令都在 `~/dockerfile/powercontext` 下用 bash 执行。服务器的登录 shell 是 zsh，不会按空格拆分变量里的命令。另外 `docker compose run -T` 会读取标准输入，所以每条命令都要加 `</dev/null`，否则会把后面的脚本内容吃掉。

先定义两个辅助函数：

```bash
# pc：在镜像里运行 powercontext CLI，绕过导出时的主机路径检查（原因见「已知问题」）
PY='import re,sys; import powercontext.builtin.portability.bundle as b; b._ABSOLUTE_HOST_PATH=re.compile(r"(?!)"); from powercontext.cli.app import main; sys.argv[0]="powercontext"; sys.exit(main())'
pc()  { docker compose run --rm --no-deps -T -v ~/powercontext-archive:/archive --entrypoint python powercontext -c "$PY" "$@" </dev/null; }
# pcr：原样运行 powercontext CLI
pcr() { docker compose run --rm --no-deps -T --entrypoint powercontext powercontext "$@" </dev/null; }
```

第一步，停服并导出。这一步 `.env` 还是旧配置：

```bash
docker compose stop
sudo install -d -o 10001 -g 10001 -m 700 ~/powercontext-archive
pc archive export --scope-id <scope_id> --output /archive/pc-$(date +%Y%m%d).pcb   # 每个 Scope 一个 --scope-id
pc archive inspect /archive/pc-$(date +%Y%m%d).pcb
```

`inspect` 会列出各类记录的数量，和 `powercontext stats` 对一下。

第二步，旧库改名保留，建一个空目录：

```bash
sudo mv ~/powercontext-data ~/powercontext-data.pre-migrate-$(date +%Y%m%d)
sudo install -d -o 10001 -g 10001 -m 755 ~/powercontext-data
```

第三步，改 `.env` 写入新的 Embedding 配置，然后用 `db-migrate` 初始化带向量的 schema：

```bash
pcr server db-migrate plan --backup skip          # 记下输出里的 plan_id，确认 affected_objects 包含 *_vec 表
pcr server db-migrate apply --plan-id <plan_id> --yes --maintenance-confirmed --backup skip --accept-no-backup
pcr server db-migrate verify                      # state=ready, server_ready=true
```

这一步不能省。直接 `archive restore` 到一个不存在的库也能成功，但建出来的库没有登记 schema 版本，Server 启动时会报 `unknown_baseline: Schema is not registered`。

第四步，恢复：

```bash
pc archive restore /archive/pc-YYYYMMDD.pcb --dry-run   # compatible=true, conflicts=0
pc archive restore /archive/pc-YYYYMMDD.pcb --yes       # 等到 projections_ready=true
```

如果中途中断，用同一个归档重新执行 `--yes`，已经写入的记录会被跳过。

第五步，启动并验证：

```bash
docker ps -aq --filter name=powercontext-powercontext-run | xargs -r docker rm -f   # 清理残留的一次性容器
docker compose up -d
curl -s http://127.0.0.1:18000/health/ready       # inference.embedding: ready
```

在客户端用 `powercontext stats` 核对记忆和 Source 的数量，用 `powercontext scope list` 确认默认 Scope 的 ID 没变。恢复不会创建新的默认 Scope，所以客户端不用改任何配置。

回滚：停服，把新的 `~/powercontext-data` 挪走，旧目录改回原名，`.env` 换回旧配置，再启动。

注意：归档不包含 Scope 绑定（workspace、session 绑定）。迁移前绑定过的项目，迁移后要重新绑定。

## 升级

```bash
cd ~/dockerfile/powercontext
git -C src fetch --depth 1 origin tag powercontext-vX.Y.Z
git -C src checkout powercontext-vX.Y.Z
# 修改 .env 的 PC_VERSION=X.Y.Z
docker compose up -d --build
cd .. && git add powercontext/src && git commit -m "feat(powercontext): upgrade to X.Y.Z"
```

升级 Server 后，客户端的 CLI 和 Claude Code 插件也要升到同一版本，否则召回会静默失效（见下文）。

## 备份

数据都在 `~/powercontext-data`。SQLite 做文件级备份时需要先停写：

```bash
docker compose stop
sudo tar czf powercontext-data-$(date +%F).tar.gz -C ~ powercontext-data
docker compose start
```

也可以用 `powercontext archive` 导出可移植的逻辑备份，命令见上文「迁移到新的 Embedding 配置」的第一步。归档不包含向量，从归档恢复时要重新计算。如果只是为了备份，直接打包数据目录恢复起来更快。

## 接入 Claude Code

插件由 Claude Code 的 `SessionStart` 和 `UserPromptSubmit` 两个 hook 加一个 HTTP MCP server 组成：

- `SessionStart`：会话开始时加载 Scope 的上下文
- `UserPromptSubmit`：每条 prompt 前调用 `/v1/context/prepare` 注入相关记忆，并把 prompt 存为 Source（可关闭）
- MCP：提供 `remember_memory`、`search_memory`、`handoff_current_work`、`continue_handoff` 等工具，供 Claude 主动保存和读取

召回和捕获都是 fail-open 的，Server 不可用时不会阻塞 prompt。

### 前提

在运行 Claude Code 的机器上：

```bash
uv tool install --force "powercontext[cli,server]==1.4.1"   # 版本与 Server 一致
powercontext --version
claude --version
python3 --version    # hook 用 PATH 上的 python3，需 3.9+
```

### 准备客户端凭据

插件从环境变量读取 Server 地址和 token，token 不能写进插件配置、`.mcp.json` 或 URL。建一个只有自己可读的文件：

```bash
mkdir -p ~/.config/powercontext && chmod 700 ~/.config/powercontext
umask 077
cat > ~/.config/powercontext/client.env <<'EOF'
POWERCONTEXT_CLIENT_SERVER_URL=https://context.example.com
POWERCONTEXT_CLIENT_API_TOKEN=<token>
POWERCONTEXT_CLAUDE_SERVER_URL=https://context.example.com
POWERCONTEXT_CLAUDE_AUTHORIZATION="Bearer <token>"
EOF
```

`<token>` 就是 Server `.env` 里的 `POWERCONTEXT_SERVER_AUTH_TOKEN`。

Claude Code 必须在加载了这些变量的 shell 里启动，MCP 的 `Authorization` 头和 hook 都依赖它。在 `~/.zshrc` 加入：

```bash
[ -f ~/.config/powercontext/client.env ] && { set -a; . ~/.config/powercontext/client.env; set +a; }
```

确认连通：

```bash
powercontext ready          # Status: ready
powercontext capabilities
```

### 安装插件

```bash
powercontext setup claude-code \
  --ref powercontext-v1.4.1 \
  --server-url https://context.example.com \
  --no-capture-prompts
powercontext doctor claude-code
```

- `--ref` 一定要写成与 Server 相同的 tag。默认值是 `master`，会装上比 Server 新的插件，可能出现 `version_mismatch`
- `--no-capture-prompts` 表示不把每条 prompt 存为 Source。没有配置 Generation 模型时不会自动提取，捕获下来的 prompt 只是原始记录；需要时可以去掉这个参数重新运行
- setup 会注册 marketplace，并在用户级安装插件，`server_url` 和 `capture_prompts` 写入用户级 `pluginConfigs`；重复运行是安全的

### 只在指定项目启用（可选）

插件装在用户级，默认对所有项目生效。没有绑定 Scope 的项目会落到 Server 的默认 Scope，仍然会召回和注入。如果只想在个别项目里使用：

```bash
claude plugin disable powercontext@powercontext --scope user

cd ~/personal/<project>
claude plugin enable powercontext@powercontext --scope local
```

这个做法没有实测过。启用后在新会话里用 `/plugin` 和 `/mcp` 确认插件只在该项目里出现。

### 为项目绑定 Scope

Scope 是记忆的隔离边界，建议一个项目一个。解析顺序：

1. 环境变量 `POWERCONTEXT_CLAUDE_SCOPE_ID`
2. 会话绑定
3. workspace 绑定，标识是 git 根目录绝对路径的 sha256
4. Server 默认 Scope

创建 Scope，记下输出的 `scp_...` ID：

```bash
powercontext scope create --title "<project>" --summary "<一句话说明>"
```

在项目目录里绑定 workspace：

```bash
cd ~/personal/<project>
SCOPE_ID=scp_xxx
WS=$(python3 -c 'import hashlib,os,pathlib,subprocess
r=subprocess.run(["git","rev-parse","--show-toplevel"],capture_output=True,text=True).stdout.strip() or os.getcwd()
print(hashlib.sha256(os.fsencode(pathlib.Path(r).resolve())).hexdigest())')
powercontext scope binding set "$SCOPE_ID" --integration claude-code --kind workspace --external-id "$WS"
```

这里的计算方式和插件 `scripts/workspace_scope.py` 中的 `workspace_binding_key` 一致。注意 ID 必须是 create 返回的 `scp_...`，不是标题。

也可以在 Claude Code 会话里让 Claude 调用 MCP 工具 `set_scope_binding` 完成绑定。

### 验证

新开一个 `claude` 会话：

1. `/hooks`：能看到 `SessionStart` 和 `UserPromptSubmit`
2. `/mcp`：`powercontext` 显示为 connected
3. 让 Claude 记一条决定，比如「记住：这个项目的部署用 Cloudflare Workers Builds」，它会调用 `remember_memory`
4. 再开一个新会话问「这个项目怎么部署的？」，看能否召回
5. 在 Dashboard（`https://context.example.com/dashboard/home`）里确认记录出现在对应 Scope 下

`powercontext doctor claude-code` 只检查安装状态，不访问 Server，记忆是否生效要按上面的步骤确认。

### 日常用法

没有配置 Generation 模型时，记忆不会自动提炼，要靠显式操作。配置了 Embedding 后，`search_memory` 的 `auto` 模式会同时用上全文检索和向量检索，换一种说法也能搜到：

| 场景 | 做法 |
|---|---|
| 记住一个决定或事实 | 让 Claude「记住 ...」，对应 `remember_memory` |
| 查之前的记忆 | 让 Claude 搜索，对应 `search_memory` |
| 结束一段工作，留交接 | 让 Claude 做 handoff，对应 `handoff_current_work` |
| 新会话接着干 | 让 Claude 读取上次的 handoff，对应 `continue_handoff` |

可选环境变量：

- `POWERCONTEXT_CLAUDE_BOOTSTRAP_CONTEXT=true`：会话开始时注入 Scope 的引导上下文，`POWERCONTEXT_CLAUDE_BOOTSTRAP_MAX_BYTES` 控制大小（512 到 8192，默认 4096）
- `POWERCONTEXT_CLAUDE_CAPTURE_PROMPTS=false`：临时关闭 prompt 捕获
- `POWERCONTEXT_CLAUDE_SCOPE_ID=scp_xxx`：临时指定 Scope，优先级最高

### 排错

| 现象 | 原因 |
|---|---|
| HTTP 401 `authentication_failed` | 启动 Claude Code 的 shell 没加载 `client.env`，或 token 与 Server 不一致 |
| HTTP 404 `version_mismatch` | 插件与 Server 版本不一致，用 `--ref powercontext-vX.Y.Z` 重装 |
| HTTP 503 或无响应 `server_unavailable` | 容器或 cloudflared 没在运行 |
| `/mcp` 里 powercontext 连接失败 | 同上，另外确认 `POWERCONTEXT_CLAUDE_AUTHORIZATION` 带有 `Bearer ` 前缀 |
| 没有召回 | 检查 Scope 绑定是否正确、`/hooks` 是否有两个 hook、版本是否一致 |

### 卸载

```bash
claude plugin uninstall powercontext@powercontext --scope user
claude plugin marketplace remove powercontext
```

从最后一个 scope 卸载时会删除插件数据目录，需要保留就加 `--keep-data`。

## 已知问题

### Dashboard 登录 403

Dashboard 登录会比较浏览器 `Origin` 的 scheme 和 Server 看到的请求 scheme。cloudflared 连接的是宿主机端口，容器看到的来源是 Docker 网关，而 uvicorn 默认只信任 `127.0.0.1` 发来的 `X-Forwarded-Proto`，于是把 scheme 当成 `http`，登录直接返回 403，根本走不到 token 校验。

解决办法：在 `.env` 设置 `FORWARDED_ALLOW_IPS=172.31.0.1`，同时在 `docker-compose.yml` 中固定 default 网络的子网，让网关 IP 不会变化。

### MCP 路径重定向

`/mcp` 会 307 重定向到 `/mcp/`，插件生成的地址是不带斜杠的 `${server_url}/mcp`。手动配置 MCP 客户端时直接写 `https://context.example.com/mcp/`。

### archive export 报 absolute host path

`archive export` 报错 `bundle contains an absolute host path`。原因是 Claude Code 插件捕获 prompt 时，会把当前工作目录写进 Source 的 `metadata.cwd`，例如 `/Users/<name>/...`。而导出会拒绝 key 为 `cwd`、`path`、`*_directory` 之类、值为绝对路径的字段，这是为了避免分发的归档泄露主机路径。

这些记录是插件自己写进去的，数据本身没有问题。上文的 `pc` 函数在调用 CLI 前，把 `powercontext.builtin.portability.bundle._ABSOLUTE_HOST_PATH` 换成一个永远不匹配的正则，只跳过这一项检查，数据原样导出。这样导出的归档里会带有主机路径，只在本机使用，不要对外分发。升级 PowerContext 后，要确认这个内部变量名有没有改。
