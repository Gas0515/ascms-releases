# ASCMS

ASCMS is a self-hosted CMS built with NestJS 11 and Vue 3. It ships with an installation wizard, content/category/model management, custom forms, a template engine, backup & restore, and online upgrades.

This is the **official release repository**. It only contains release artifacts and documentation, not source code.

- Website: <https://ascms.cmsuse.com>
- Live demo: <https://demo.cmsuse.com>
- Latest release: [Gitee Releases](https://gitee.com/gas0324/ascms-releases/releases/latest)
- GitHub mirror: <https://github.com/Gas0515/ascms-releases>
- Docker image: <https://hub.docker.com/r/gas0324/ascms>

## Downloads

Open the latest Release and download an attachment:

| Asset | Purpose |
| --- | --- |
| `ascms-<version>.zip` | **Recommended.** Complete package (backend `dist`, built admin frontend, `init.sql`). Used for manual installs and, from 1.0.3, for online upgrades |
| `program-<version>.zip` | Legacy online-upgrade package. Upgraders in 1.0.0–1.0.2 only recognize this prefix. 1.0.3 provides a compatibility copy; 1.0.4+ no longer publishes it |
| `upgrade-<version>.sql` | Incremental database script, only present when the release changes the schema. The upgrader runs it automatically |

> ⚠️ The auto-generated `v<version>.zip` / `v<version>.tar.gz` files on the Release page are source snapshots (this repository only contains documentation). They **cannot be deployed or used for upgrades**. Download only the assets listed above.

## Online upgrade (recommended)

1. Sign in to the admin panel and open **System → System Upgrade**
2. Click **Check for updates**, then **Upgrade now**
3. The system downloads the package, backs up the database, runs incremental SQL, replaces program files, and restarts

Only `dist`, `package.json`, and `frontend` are replaced. `.env`, `.installed`, `data`, `logs`, `backup`, `backend/public`, and `backend/sql` are preserved. Private templates are backed up before replacement and restored afterwards.

Notes:

- The current version is read from `as_system.version` (since 1.0.2), then `data/version`, then the packaged `package.json`
- A full database backup is taken before every upgrade; rollback of schema changes relies on that backup
- Upgrade versions in order. The upgrader collects every SQL attachment in the version range
- **Docker deployments**: official image `gas0324/ascms` ([Docker Hub](https://hub.docker.com/r/gas0324/ascms)). `/app/backend` and `/app/frontend` are persisted as named volumes, so recreating the container keeps both code and configuration. Upgrade from **System → System Upgrade**; do not replace the image to upgrade

## Docker deployment

Official image `gas0324/ascms`, with config in [`docker/docker-compose.yml`](./docker/docker-compose.yml). You only need a MySQL instance ready:

```bash
curl -O https://gitee.com/gas0324/ascms-releases/raw/main/docker/docker-compose.yml
docker compose up -d
# open http://<host>:9000 and finish the installation wizard
```

- Defaults to `gas0324/ascms:latest`, which always points at the newest release; pin a version with `ASCMS_VERSION=<version>` in the `image` line or `.env`
- Listens on `9000` by default, override with `ASCMS_PORT`
- `/app/backend` and `/app/frontend` are named volumes (code, `.env`, `.installed`, `data`); recreating the container keeps them, but **do not upgrade by swapping the image**
- Upgrade from **System → System Upgrade**

Database host: the service name (e.g. `mysql`) when MySQL is on the same Docker network; the machine IP when MySQL runs elsewhere (allow remote access); on a Linux host that needs `host.docker.internal`, add `extra_hosts: ["host.docker.internal:host-gateway"]` (Docker 20.10+) to the service.

## Manual installation

Requirements:

| Item | Requirement |
| --- | --- |
| Node.js | 20 LTS or newer |
| MySQL | 5.7 or newer (8.0 recommended) |
| OS | Linux x64 / Windows |
| Memory | 1 GB or more recommended |
| Disk | 2 GB or more recommended |

```bash
# 1. Extract
unzip ascms-<version>.zip -d /www/ascms
cd /www/ascms/backend

# 2. Install production dependencies
npm install --omit=dev

# 3. Start
NODE_ENV=production node dist/main.js
```

The app listens on port `9000` by default (`PORT` overrides it). On first start, `.installed` is missing, so open `http://<host>:9000/install` and complete the wizard with your database and site settings. The schema is created automatically. The admin URL is the `FRONTEND_ROUTE` value in `.env`.

For production, run the process under PM2 or systemd and put Nginx/OpenResty in front of it (`client_max_body_size 50m`; WebSocket `/socket.io/` is required for upgrade progress).

> Full Docker, reverse proxy, and HTTPS instructions: <https://ascms.cmsuse.com/deploy>

## Version history

Changelogs and downloads for every version are on the Release page:

- [Gitee Releases](https://gitee.com/gas0324/ascms-releases/releases)
- [GitHub Releases](https://github.com/Gas0515/ascms-releases/releases)

Latest version: [Gitee Releases latest](https://gitee.com/gas0324/ascms-releases/releases/latest)

## Feedback

- Issues: <https://gitee.com/gas0324/ascms-releases/issues>
- Contact: <https://ascms.cmsuse.com/contact>

---

© ASCMS. This repository is used for official release distribution only.