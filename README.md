# ICCOA CarLink Cluster — UNI‑V 优化版

> **Fork 来源：** [jiuyueji/iccoacarlink-cluster（Gitee）](https://gitee.com/jiuyueji/iccoacarlink-cluster)

本仓库用于发布面向长安 UNI‑V 的 CarlinkCluster 修改版 APK 和版本说明。上游项目源码仍位于 Gitee；此 GitHub 仓库发布的是修改版安装包，不是 Gitee 源码镜像。

## 下载

请从 [Releases](https://github.com/RicardoQuan/iccoacarlink-cluster/releases/latest) 下载 `CarlinkCluster-UNI-V-optimized.apk`。

最新版本：**v11**

- 包名：`com.syncore.carlink`
- SHA‑256：`879BFC77AF321016976C661B6B7551BCF7C2E764D35103CE68FD0338EEC36297`

## 修改内容

- 主屏加入 36dp 空心圆快捷控制，可在屏幕上拖动，位置会在重新进入互联页后恢复。
- 四向菜单采用白色图标，围绕小圆居中；方向可在设置中绑定。
- 下键退出会请求车机停止当前投屏应用，停止 CarLink/ShareLink 后台服务、移除应用任务并结束本机互联进程。
- 增加副屏画面适配选项和飞屏恢复看门狗；调整音频焦点变化时的 PCM 播放行为。

## 兼容与验证

- 测试车型：长安 UNI‑V 2022 款；手机：vivo X200s / OriginOS 7。
- 修改版在 Huawei DBY‑W09 测试设备上通过 ICCOA 连接验证。
- v11 退出时车机 `stopApp` 返回 `accepted=true`；用户确认车机返回桌面且后台清理生效。本机 CarlinkCluster 服务和进程在 15 秒后仍未重启。
- APK 使用本项目本地签名；与原版签名不同。安装原版用户需先备份设置并卸载原版，再安装此修改版。之后同签名更新可直接覆盖安装。

## 上游

- [Gitee：jiuyueji/iccoacarlink-cluster](https://gitee.com/jiuyueji/iccoacarlink-cluster)
