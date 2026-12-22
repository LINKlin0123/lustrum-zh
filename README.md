# LUSTRUM 简体中文版（非官方构建）

[LUSTRUM](https://github.com/chiuta/LUSTRUM) 0.9.1 的简体中文本地化构建。LUSTRUM 是一款离线 Android 存储清理工具：查重复文件、相似照片、大文件、卸载残留和缓存，所有删除都需要确认；**没有申请 `INTERNET` 权限**。

> 本仓库不是官方仓库。官方项目由 Alexandru-Ionuț Chiuță (Alexio) 维护：<https://github.com/chiuta/LUSTRUM>。

## 下载

- 安装包：[Releases](https://github.com/LINKlin0123/lustrum-zh/releases/latest) → `lustrum-0.9.1-zh.apk`
- 校验文件：[`CHECKSUMS.txt`](CHECKSUMS.txt)

| 项目 | 值 |
|---|---|
| 包名 | `tf.trom.lustrum` |
| 版本 | 0.9.1（versionCode 10） |
| 文件大小 | 2,345,675 字节（约 2.3 MB） |
| SHA-256 | `548a0bb5c98a7d1199b8e5707f1132136f3160ab93881794d6ce12236a35f61d` |
| 系统要求 | Android 11+（minSdk 30） |
| 原生架构 | arm64-v8a、armeabi-v7a、x86、x86_64 |
| 签名 | APK v2 校验通过；证书 `CN=LUSTRUM, O=TROM, C=RO` |

## 这个版本改了什么

- 基于官方 LUSTRUM 0.9.1 源码重建，在官方翻译源文件 `tools/app-i18n.json` 中新增简体中文，再构建 APK（构建者说明为 178 条；拆包实测 APK 内含 177 条 `(zh)` 资源字符串）。
- 除上述本地化内容外，不包含其他已知功能改动。
- 保留官方包名、版本号和签名证书（官方构建使用仓库内公开的 `tools/lustrum-public.jks` 签名）。

## 安装

1. 从 [Releases](https://github.com/LINKlin0123/lustrum-zh/releases/latest) 下载 `lustrum-0.9.1-zh.apk`。
2. Android 提示时，允许“安装未知来源应用”。
3. 打开 LUSTRUM，授予媒体权限后点“扫描”；“所有文件访问”“使用情况访问”等按需开启。

## 权限说明

| 权限 | 用途 |
|---|---|
| 媒体（照片/视频/音频） | 扫描媒体文件；删除时由 Android 系统弹窗确认 |
| 所有文件访问（可选） | 文档、垃圾文件、卸载残留、空文件夹和照片压缩 |
| 使用情况访问（可选） | 应用缓存大小与最近使用时间 |
| 卸载应用 | 从应用列表中卸载其他应用 |

APK 未声明 `INTERNET` 权限，不需要联网，无账号、无统计、无广告。

## 校验

```bash
sha256sum -c CHECKSUMS.txt
```

预期输出：`lustrum-0.9.1-zh.apk: OK`

## 许可与署名

- 原项目以 **Apache License 2.0** 发布，Copyright 2026 Alexandru-Ionuț Chiuță (Alexio) <alexio@trom.tf>。
- 本仓库保留 [`LICENSE`](LICENSE) 与 [`NOTICE`](NOTICE)；其中 `NOTICE` 末尾附有本非官方构建的修改说明。
- 本构建为非官方简体中文本地化版本，与原作者无隶属或背书关系；原作者不为此构建提供支持。

## 仓库内说明

`release/` 目录保存的是安装包的 Base64 分片，作为仓库内归档；GitHub Actions 工作流会在这些分片就绪后校验 SHA-256，并自动把原始 APK 发布到 Releases。用户下载请直接使用 Releases 中的 `lustrum-0.9.1-zh.apk`。
