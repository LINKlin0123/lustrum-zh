LUSTRUM 0.9.1 简体中文版（非官方构建）

- 基于官方 LUSTRUM 0.9.1 源码重建，在官方翻译源文件 `tools/app-i18n.json` 中补充简体中文（构建者说明为 178 条；APK 内实测含 177 条 `(zh)` 资源字符串）。
- 保留官方包名 `tf.trom.lustrum`、版本 `0.9.1`（versionCode 10）；minSdk 30（Android 11+），targetSdk 35。
- 未申请 `INTERNET` 权限，完全离线运行；权限与官方版本一致。
- 安装包大小：2,345,675 字节（约 2.3 MB）；包含 arm64-v8a / armeabi-v7a / x86 / x86_64 原生库。
- APK v2 签名校验通过，证书：CN=LUSTRUM, O=TROM, C=RO（与官方公开签名配置一致）。

安装方式：
1. 下载 `lustrum-0.9.1-zh.apk`。
2. 允许“安装未知来源应用”。
3. 打开 LUSTRUM，授予媒体权限后点“扫描”；文档、应用缓存等权限按需开启。

SHA-256：
`548a0bb5c98a7d1199b8e5707f1132136f3160ab93881794d6ce12236a35f61d`

原项目：https://github.com/chiuta/LUSTRUM （Apache-2.0，作者 Alexandru-Ionuț Chiuță / Alexio）
本仓库为非官方简体中文构建，与本项目相关的反馈请提交至本仓库；原作者不为此构建提供支持。
