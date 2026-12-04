# ICCOA CarLink Cluster · UNI-V 优化版

为长安 UNI-V 提供 ICCOA 手机互联、仪表副屏飞屏和主屏悬浮快捷操作。此仓库发布优化版 APK 和版本说明。项目 fork 自 [Gitee 上的 jiuyueji/iccoacarlink-cluster](https://gitee.com/jiuyueji/iccoacarlink-cluster)。

![项目总览，展示 ICCOA 中控和仪表副屏的关系](docs/images/01-overview.png)

## 下载与更新

**v45** 在「设置 → 在线升级」中打开最新 APK 的下载链接。仓库已公开，下载无需登录。下载后打开 APK 完成安装。若车机无法启动浏览器，会显示可复制的链接。 [直接下载最新版 APK](https://github.com/RicardoQuan/iccoacarlink-cluster/releases/latest/download/CarlinkCluster-UNI-V-optimized.apk) · [查看版本记录](https://github.com/RicardoQuan/iccoacarlink-cluster/releases)

- 安装包 `CarlinkCluster-UNI-V-optimized.apk`
- 应用包名 `com.syncore.carlink`
- v45 SHA-256 `AE62B8893DB9CA8893E9E175903E647DAEFC4BF42FFDAB3DBDD0DA751403B82B`

使用同一签名的优化版可直接覆盖安装。从原版迁移时，请先备份设置，卸载原版后再安装优化版。

## 特色功能

- **仪表画面适配**提供全屏、避让和自定义配置。可独立调整缩放、留白和裁剪，给空白区域导入背景照片。
- **测试副屏**预览当前互联主屏。暂时没有视频时显示示例，拖动参数时实时更新。
- **六键悬浮菜单**支持拖动与位置记忆。启用的动作均匀分布，可自定义快捷键，设置键始终可用。
- **飞屏诊断**记录副屏识别、视频首帧和重试信息，设置页和悬浮菜单都可打开。

![仪表画面配置和实时预览](docs/images/02-instrument-profiles.png)

![可拖动的六键悬浮菜单与默认动作](docs/images/03-floating-shortcuts.png)

![GitHub 在线升级入口和飞屏诊断日志](docs/images/04-update-and-logs.png)

## 验证范围

已有长安 UNI-V 2022 款、vivo X200s / OriginOS 7 和 Huawei DBY-W09 平板的测试记录。v43 在平板验证了测试副屏持续显示及实时调整。v45 已通过 APK 对齐、签名和版本号检查，实车点击升级入口待确认。
