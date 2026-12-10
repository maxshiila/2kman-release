# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **2.0.25** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.25/MAN-2.0.25-win-x64.exe) |
| macOS 13+ · Apple Silicon | **2.0.25** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.25/MAN-2.0.25-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

2.0.25 是 2.0 正式版的更新版本，Windows 和 Mac 同步发布：主界面改成一个窗口——串流画面嵌进主窗口、多台设备用分页切换、新增本地录屏（带手柄操作）；设置合并成一个大窗口，Xbox 新增 1440p 画质（试验），并修复黑切、突破、试炼等多处问题。已装 2.0.x 的用户在软件内更新即可。

[2.0.25 更新清单](RELEASE-NOTES-2.0.25.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 2.0.25 安装包 SHA-256：

`069d0b43432f6403a729540b85e79f55810f1267cf3b646e457cad7031ff2a7a`

Mac 2.0.25 DMG SHA-256：

`b5587f16f48c25eeb74f6badfbfb12a61b071257b8674776c2b33c3df33408e7`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
