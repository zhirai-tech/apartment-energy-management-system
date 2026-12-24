# 公寓能源管理系统

公寓和宿舍的用电管理：按房间看功率、限额、自动断电和次日恢复。

<p>
  <a href="https://zhirai.cloud/#work/apartment-energy-management-system"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/apartment-energy-management-system/releases"><img src="https://img.shields.io/badge/version-v1.1.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> 项目主页：https://zhirai.cloud/#work/apartment-energy-management-system · [更新记录](https://github.com/zhirai-tech/apartment-energy-management-system/releases) · [English](README.md)

接小米 / 米家插座，把每个房间的实时功率、每日用电量、限额集中到一块面板上。

超阈值会真的断电，不是只报警；第二天自动恢复供电。适合公寓、宿舍、出租屋这种按房间分摊电费的场景。

![公寓能源管理系统](docs/images/zhirai-dashboard-rooms.png)

## 功能特性

- 米家设备接入与房间绑定
- 仪表盘总览与房间级控制
- 超限自动断电 + 次日自动恢复
- 告警中心与操作审计日志
- 独立趋势图表与房间详情页

## 环境要求

| 项 | 要求 |
| --- | --- |
| 支持平台 | Web / Docker |
| 技术栈 | React / Node.js / PostgreSQL / Redis |
| Node.js + npm | 前后端在同一个仓库里 |
| PostgreSQL | DATABASE_URL |
| Redis | REDIS_URL |
| 小米账号 | XIAOMI_USERNAME / XIAOMI_PASSWORD |
| 部署 | 支持 Docker |

## 安装

1. **装依赖**

   ```bash
   npm install
   ```

2. **拷环境变量模板**

   ```bash
   cp server/.env.example server/.env
   ```

3. **填 .env** — 至少要配 DATABASE_URL、REDIS_URL、JWT_SECRET、PORT、CORS_ORIGIN、XIAOMI_USERNAME、XIAOMI_PASSWORD。真实凭据只放在本地 .env 或服务端环境变量里，别提交到仓库。

4. **启动开发环境**

   ```bash
   npm run dev
   ```

5. **访问** — 前端 http://localhost:3000，后端 http://localhost:3001。

## 使用

- 不想自己编译：直接下 [发布包](https://github.com/zhirai-tech/apartment-energy-management-system/releases/download/v1.1.0/zaem-energy-manager-v1.1.0-client-dist.zip)
- 运行环境：Web / Docker
- 前端 http://localhost:3000，后端 http://localhost:3001。

## 常见问题

**Q：断电后会不会一直断着？**

不会，系统第二天会自动恢复供电。

**Q：能部署到服务器吗？**

能，README 里有 Docker 部署章节，PostgreSQL 和 Redis 是外部依赖。

## 更新记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| `v1.1.0` | 2026-12-19 | 超限断电后次日自动恢复 |
| `v1.0.4` | 2026-12-01 | 房间详情页加趋势图 |

完整记录见 [Releases](https://github.com/zhirai-tech/apartment-energy-management-system/releases)。

## 已知问题

- PostgreSQL 与 Redis 是外部依赖，需要自己准备

## 许可

MIT — see [LICENSE](LICENSE).

## 作者与联系

智睿工作室（ZHIRAI Studio）· <https://zhirai.cloud> · [全部作品](https://zhirai.cloud/#works)

## 更多文档

- [STANDARD.md](STANDARD.md)
- [docs/DEPLOY-2026-10-19.md](docs/DEPLOY-2026-10-19.md)
- [docs/AUDIT-2026-10-18.zh-CN.md](docs/AUDIT-2026-10-18.zh-CN.md)
- [docs/UPGRADE-PLAN-2026-10-18.zh-CN.md](docs/UPGRADE-PLAN-2026-10-18.zh-CN.md)
