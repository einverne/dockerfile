# qBittorrent

The default username and password is admin/adminadmin, try to change it after booting up in the WEB UI. Newer images print a temporary password in `docker logs qbittorrent` instead.

qBittorrent default 6881 port is usually blocked by many trackers. So I replace it with 49153. Remember to modify it in the settings after booting up. If the torrent is showing stalled status, remember to change the Listening port to 49153 which is defined in the `docker-compose.yml`.

	cp env .env
	mkdir -p ~/qbittorrent/{config,downloads,watch}
	docker compose up -d

Per-host settings (image tag, download path, WebUI port) go in `.env`; see the comments in `env`.

## Seedbox with an HTTPS WebUI

`docker-compose.caddy.yml` adds [Caddy](https://caddyserver.com/) in front of the WebUI with an automatic Let's Encrypt certificate. Enable it with `COMPOSE_FILE` in `.env`, and publish the WebUI on localhost only:

	COMPOSE_FILE=docker-compose.yml:docker-compose.caddy.yml
	QB_WEBUI_PUBLISH=127.0.0.1:8080
	QB_DOMAIN=qb.example.com
	ACME_EMAIL=you@example.com
	CADDY_BIND_IP=203.0.113.10
	CADDY_DATA_PATH=/home/user/caddy

Then in qBittorrent, under Web UI, enable reverse proxy support with trusted proxies `172.16.0.0/12`, so the login ban (5 failures, 1 hour) sees the real client IP.

To also reach the WebUI over Tailscale: `sudo tailscale serve --bg --https=443 http://127.0.0.1:8080`. That is why Caddy binds the public IP only.

Settings worth changing on a seedbox with many torrents on HDD:

- Disk IO type: Simple pread/pwrite. The POSIX backend is single-threaded and rechecks at a few MB/s.
- Disable torrent queueing, otherwise only 5 torrents are active.
- Disable DHT, PeX and LSD for private trackers.

- <https://www.qbittorrent.org/>
