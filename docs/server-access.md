# PaperLens 服务器权限

PaperLens 已于 2026-11-10 从 `qqbot-server` 移除，原 `paperlens.aktools.cn` 站点已下线。

已删除服务账号 `paperlens`、协作者账号 `paperlens-dev1` / `paperlens-dev2` / `paperlens-dev3` 及各自主目录，删除 `paperlens` / `paperlens-isolated` 项目组。管理员 `ntgmc` 保留原有管理权限。

项目的受限 sudo、SSH 限制、CI 部署公钥、隔离 ACL、用户 slice 资源配置及 rootless Docker 开机启动已清理。`paperlensctl` 与部署接收器已删除。

原 `/opt/paperlens` 工作区、发布包、配置和备份，以及 `/var/lib/paperlens` Docker 数据均已删除，`127.0.0.1:18090` 监听已释放。

重新部署时需重新准备账号与权限，部署工具见 [部署说明](deployment.md)。
