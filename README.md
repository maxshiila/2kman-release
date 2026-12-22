# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.0.2** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.2/MAN-3.0.2-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.0.2** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.2/MAN-3.0.2-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.0.2 是 3.0 的更新版本，Windows 和 Mac 同步发布：锁绿提前量可以起名存成方案、点名字切换；松手时刻重新算，丢包后恢复更快；720p 浅色背景和采集卡偏暗的画面也能认条；首页、任务页、连接画面和战报全新界面。已装 3.0.x 的用户在软件内更新即可。

[3.0.2 更新清单](RELEASE-NOTES-3.0.2.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.0.2 安装包 SHA-256：

`6ec7778d9a39cbe6743fec05e4c580d7c10479f472f0872f636f21079cdb7c70`

Mac 3.0.2 DMG SHA-256：

`4c50ab477575f42d154e14c4f5d9c4cbf0b1081b1b9d0618b01a1f84c48132cd`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
