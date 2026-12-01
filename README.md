# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **2.0.21** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.21/MAN-2.0.21-win-x64.exe) |
| macOS 13+ · Apple Silicon | **2.0.21** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.21/MAN-2.0.21-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

2.0.21 是 2.0 正式版的更新版本，Windows 和 Mac 同步发布：主界面整体改版，新增 PC 平台内测（仅足球 27 黑切，游戏电脑装「游戏电脑设定工具」），街球之王撤掉超级随机和出界玩法，MT 关键时刻和称霸赛人物走到画面边上也能认到。已装 2.0.x 的用户在软件内更新即可。

[2.0.21 更新清单](RELEASE-NOTES-2.0.21.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 2.0.21 安装包 SHA-256：

`71f36ebda530ff1ac1a587230568e5035611839bde6e87b27f44f32068514a2b`

Mac 2.0.21 DMG SHA-256：

`7da2ea073ef286740126784f462c3cf788b4a1e57e8c26494084a2dd70da1fe0`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
