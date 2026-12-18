[English](README.md) | **简体中文** | [个人网站](https://zhirai.cloud)

# 公寓能源管理系统

面向公寓、宿舍、出租房和多房间场景的用电集中管理平台。它接入小米 / 米家电源控制设备，把分散的设备状态、实时功率、每日用电、历史能耗、告警、手动断电和自动恢复流程集中到一个可操作的 Web 看板中。

**最新发布：** [v1.1.0](https://github.com/zhirai-tech/apartment-energy-management-system/releases/tag/v1.1.0) · **许可证：** MIT

![ZHIRAI 公寓能耗管理看板](./docs/images/zhirai-dashboard-overview.png)

## 系统能做什么

### 1. 连接小米 / 米家设备

系统可以登录小米 / 米家账号、发现支持的设备并同步到本平台。连接后可以查看设备在线状态、把设备映射到房间或空间、刷新同步状态，不需要在米家 App 和后台之间来回切换。

当前登录流程包括：用户名密码登录、基于会话的登录、邮箱验证码流程、浏览器安全验证流程。系统不是静态看板，而是包含真实的设备接入链路。

### 2. 看板优先的全局视图

看板展示今日总用电、今日总费用、在线/离线设备数、未解决告警数、最新告警、实时房间功率、每间房日用电、每间房日限额、断电状态和限额执行开关。操作员可以一眼看出哪些房间正在用电、接近限额、已经被断电，以及是否需要处理。

### 3. 房间级控制

系统按房间或空间组织，而不是只看一个总电表。每个房间可以有自己的日限额和独立的限额断电开关；达到限额时按规则执行断电。

### 4. 自动断电，不只是监控

每间房可配置每日限额，并可独立启用或关闭限额自动断电。达到日限额 100% 时触发自动断电。

### 5. 次日自动恢复

系统按配置的复位时间切换到新业务日，因限额自动断电的房间可以在次日恢复供电。

### 6. 其他能力

- 告警在 80% / 90% / 95% 等阈值逐级升级，并显示在看板、侧栏和告警中心
- 能耗统计优先使用设备返回的真实累计值，避免把瞬时功率误当累计电量
- 专用的趋势图表与每间房详情页
- 集中的告警中心与审计日志（记录限额修改、断电和恢复等操作）
- 业务时区处理与移动浏览器访问

## 适用场景

- 公寓用电管理
- 合租房按房间执行日限额
- 宿舍断电与次日恢复流程
- 仍使用小米 / 米家设备的海外部署
- 希望在同一后台完成监控和电源控制的团队

如果只是单间房、偶尔看一下米家状态，这个系统可能比需要的更重；它面向多房间、多设备、长期运行的管理场景。

## 主要页面

看板、图表、房间详情、系统设置、告警中心、操作日志。

## 技术栈

- **前端：** React、TypeScript、Vite、Tailwind CSS、TanStack Query、Zustand、ECharts
- **后端：** Node.js、Express、Prisma、PostgreSQL、Redis、Socket.IO、node-cron
- **部署：** Docker、Docker Compose

## 项目结构

```text
client/          Web 前端
server/          API、小米集成、实时计算、定时任务和业务逻辑
shared/          前后端共享类型
deploy/remote/   远程部署配置
docs/images/     README 使用的图片
```

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

后端模板位于 `server/.env.example`。复制为本地配置：

```bash
cp server/.env.example server/.env
```

至少需要配置：

- `DATABASE_URL`
- `REDIS_URL`
- `JWT_SECRET`
- `PORT`
- `CORS_ORIGIN`
- `XIAOMI_USERNAME`
- `XIAOMI_PASSWORD`

不要把真实凭据提交到仓库；本地 `.env` 只保存在本机或服务端环境变量中。

### 3. 启动本地开发

```bash
npm run dev
```

默认端口：

- 前端：`http://localhost:3000`
- 后端：`http://localhost:3001`

> Quick Start 目前只列基础步骤；数据库迁移/初始化命令见 `server/package.json` 的 `prisma:*` 脚本与 `CHANGELOG.md`。实际运行需要 PostgreSQL、Redis 和小米设备账号。

## Docker 部署

```bash
docker compose up -d
```

推荐的生产部署模型：PostgreSQL 做持久化，Redis 做缓存和运行时状态，后端放在容器中，前端由静态服务器或 Web 服务器提供。

## 许可

MIT License；再分发时保留 [LICENSE](LICENSE) 和 [NOTICE](NOTICE) 中的版权与许可声明。第三方组件继续适用各自的许可证。

> 历史说明：仓库早期曾使用 PolyForm Noncommercial；远程 main 的提交 `8fb06fd` 已明确把项目重新授权为 MIT，LICENSE、NOTICE 与当前 README 均以 MIT 为准。

## 作者与联系方式

**ZHIRAI · 智睿科技 · 独立开发者**

- 个人网站：[zhirai.cloud](https://zhirai.cloud)
- GitHub：[github.com/zhirai-tech](https://github.com/zhirai-tech)
- 技术支持：[xtang3125@gmail.com](mailto:xtang3125@gmail.com)
- 商务合作：[zhirai@zhirai.cloud](mailto:zhirai@zhirai.cloud)
- 品牌口号：*Build Ideas Into Reality / 把想法变成现实*
- 版权：© 2026 智睿科技 保留所有权利。
