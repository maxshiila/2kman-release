# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.0.1** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.1/MAN-3.0.1-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.0.1** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.1/MAN-3.0.1-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.0.1 是 3.0 的更新版本，Windows 和 Mac 同步发布：Windows 开放高级功能（输入卡密解锁，支持采集卡手动串流和 Titan Two 实体 R3 原地投篮）；锁绿提前量按采集卡和串流分开记；修好直线条中距离出手偏晚、箭头条早放和晚认；采集卡画面不再发糊。已装 3.0.0 的用户在软件内更新即可。

[3.0.1 更新清单](RELEASE-NOTES-3.0.1.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.0.1 安装包 SHA-256：

`630810bcee111330d814128bd6ac8cea84949878d0a571ee76eedafdd07a1fe3`

Mac 3.0.1 DMG SHA-256：

`f2dbde6b3ee773dfbf9f69355528095bad8e53c32e1a68a8139a785064307e5a`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
