# Apartment Energy Management System

Power management for apartments and dorms: per-room live power, limits, auto cut-off and next-day restore.

<p>
  <a href="https://zhirai.cloud/#work/apartment-energy-management-system"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/apartment-energy-management-system/releases"><img src="https://img.shields.io/badge/version-v1.1.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> Project page: https://zhirai.cloud/#work/apartment-energy-management-system · [Releases](https://github.com/zhirai-tech/apartment-energy-management-system/releases) · [中文文档](README.zh-CN.md)

Connects Xiaomi / Mi Home plugs and puts per-room live power, daily usage and limits on one dashboard.

Crossing a threshold really cuts power, it is not just an alert, and supply is restored automatically the next day. Built for apartments, dorms and shared rentals that split the bill per room.

![Apartment Energy Management System](docs/images/zhirai-dashboard-rooms.png)

## Features

- Mi Home device onboarding and room binding
- Dashboard overview with room-level control
- Automatic cut-off on limit plus next-day restore
- Alert centre and audit log
- Dedicated trend charts and per-room detail pages

## Requirements

| Item | Requirement |
| --- | --- |
| Platforms | Web / Docker |
| Stack | React / Node.js / PostgreSQL / Redis |
| Node.js + npm | Frontend and backend in one repository |
| PostgreSQL | DATABASE_URL |
| Redis | REDIS_URL |
| Xiaomi account | XIAOMI_USERNAME / XIAOMI_PASSWORD |
| Deployment | Docker supported |

## Install

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Copy the env template**

   ```bash
   cp server/.env.example server/.env
   ```

3. **Fill in .env** — At least DATABASE_URL, REDIS_URL, JWT_SECRET, PORT, CORS_ORIGIN, XIAOMI_USERNAME and XIAOMI_PASSWORD. Keep real credentials in the local .env or server environment, never in the repository.

4. **Start development**

   ```bash
   npm run dev
   ```

5. **Open** — Frontend http://localhost:3000, backend http://localhost:3001.

## Usage

- Skip the build: grab the [release package](https://github.com/zhirai-tech/apartment-energy-management-system/releases/download/v1.1.0/zaem-energy-manager-v1.1.0-client-dist.zip)
- Runs on: Web / Docker
- Frontend http://localhost:3000, backend http://localhost:3001.

## FAQ

**Q: Does a cut-off stay off?**

No, power is restored automatically the next day.

**Q: Can it run on a server?**

Yes, the README has a Docker deployment section; PostgreSQL and Redis are external dependencies.

## Changelog

| Version | Date |
| --- | --- |
| `v1.1.0` | 2026-12-19 |
| `v1.0.4` | 2026-12-01 |

Full history and assets: [Releases](https://github.com/zhirai-tech/apartment-energy-management-system/releases).

## Known issues

- PostgreSQL and Redis are external dependencies you have to provide yourself.

## License

MIT — see [LICENSE](LICENSE).

## Author & Contact

ZHIRAI Studio · <https://zhirai.cloud> · [All works](https://zhirai.cloud/#works)

## More documentation

- [STANDARD.md](STANDARD.md)
- [docs/DEPLOY-2026-10-19.md](docs/DEPLOY-2026-10-19.md)
- [docs/AUDIT-2026-10-18.zh-CN.md](docs/AUDIT-2026-10-18.zh-CN.md)
- [docs/UPGRADE-PLAN-2026-10-18.zh-CN.md](docs/UPGRADE-PLAN-2026-10-18.zh-CN.md)
