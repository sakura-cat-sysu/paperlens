# 部署状态与手动发布

## 当前状态

2026-11-10，PaperLens 已从 `qqbot-server` 下线。原站点域名为 `paperlens.aktools.cn`，DNS 记录尚未修改。

已清理项目的六个容器、三个持久卷、独立 rootless Docker 及其镜像和构建缓存、发布目录、生产配置、上传文件和数据库备份。项目专用账号、权限配置、Nginx 站点、TLS 证书及续期 hook 也已删除。服务器上的其他项目继续运行。

GitHub 的 `Deploy production` 工作流已禁用，发布工作流文件 `.github/workflows/deploy.yml` 已移除。四项 `DEPLOY_*` Secrets 和服务器上的 CI 专用 SSH 公钥已删除。仓库仍保留空的 `production` 环境，删除它需要仓库管理员权限。`Quality` 工作流继续执行测试、契约检查和镜像构建。

## 手动发布工具

仓库保留 Compose 配置与 `deploy/` 工具，供重新准备部署环境后手动使用：

| 文件 | 用途 |
| --- | --- |
| `compose.yaml` | API、Worker、Beat、PostgreSQL、RabbitMQ 和独立 HTTPS 入口 |
| `compose.shared.yaml` | 共用服务器模式，由宿主机 Nginx 代理到 loopback 端口 |
| `deploy/production.env.example` | 生产配置模板 |
| `deploy/build.sh` | 使用国内依赖源构建镜像，记录本机镜像 ID 与提交 SHA |
| `deploy/deploy.sh` | 串行发布、备份、迁移、等待 Worker、核对前后端版本和失败恢复 |
| `deploy/backup.sh` | PostgreSQL 自定义格式备份 |
| `deploy/nginx/` | 宿主机与容器 Nginx 配置模板 |

重新部署需要管理员准备服务账号、Docker、生产配置、域名、证书、发布目录及备份存储。原 `/opt/paperlens`、服务账号和 `paperlensctl` 已删除，不能继续使用原服务器操作命令。

`deploy/deploy.sh` 默认使用 `/opt/paperlens`，也可通过 `PAPERLENS_ROOT` 指定根目录；参数为已准备好的 release 目录。根目录中存在 `shared-host` 标记时，会使用 `compose.shared.yaml` 并在本机构建镜像；否则需要预先准备 release 的 `images.env` 和可拉取的镜像。共用服务器应由宿主机代理提供 TLS，避免占用其他项目的 80 / 443 入口。

模型配置见 [README](../README.md#模型配置)。生产配置应仅对服务账号可读，修改后需重建 API、Worker 和 Beat 以加载新环境变量。

游客体验默认开启，由数据库迁移建立独立游客身份及来源创建限流表，原有账号保持普通账号属性。未配置相关变量时按游客每天 10 次、普通账号每天 20 次运行；`ALLOW_GUESTS=false` 可关闭游客体验，`GUEST_DAILY_ANALYSES`、`GUEST_MAX_DOCUMENTS` 与 `GUEST_ENTRIES_PER_WINDOW` 可分别调整游客分析次数、文献容量和每来源 15 分钟新建游客上限。额度在 UTC 零点重置。部署时先执行迁移，再启动新版 API。

## 数据与发布边界

手动发布使用 `flock` 串行执行，部署前备份数据库，运行 Alembic 迁移，等待当前 Worker 完成，再更新应用并核对 API 与前端提交 SHA。失败时恢复上一应用镜像；数据库不自动降级，迁移需保持前后版本兼容。

数据库备份包含正文、任务、报告与账号，需要保密；原始 PDF 需单独备份持久文件卷。重新部署时应配置异机备份目的地和保留周期。

日常更新应保留数据库与文件卷。`docker compose down -v` 会删除持久数据，只适用于明确需要清除数据的场景。
