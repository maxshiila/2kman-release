# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **2.0.22** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.22/MAN-2.0.22-win-x64.exe) |
| macOS 13+ · Apple Silicon | **2.0.22** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.22/MAN-2.0.22-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

2.0.22 是 2.0 正式版的更新版本，Windows 和 Mac 同步发布：修好足球 27 黑切两人配合时不开球（门将当上队长退不下来、队长不按继续），PC 手动串流支持鼠标和常用快捷键，运行结束不断开游戏电脑，手动串流运行中可以直接切换任务。已装 2.0.x 的用户在软件内更新即可。

[2.0.22 更新清单](RELEASE-NOTES-2.0.22.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 2.0.22 安装包 SHA-256：

`a07f35f1805e31f921852d6379867189e887ad732f37c77e9e5a731c677fb20e`

Mac 2.0.22 DMG SHA-256：

`44ed26e70d88504e518f9e06698409a276caaf36bbadac8ae568689456420436`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
