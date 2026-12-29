# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.1.2** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.2/MAN-3.1.2-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.1.2** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.2/MAN-3.1.2-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.1.2 Windows 和 Mac 同步发布：可以收进右下角接着跑，桌面留一块悬浮窗；自动休息重新做了，全部任务共用一份；自己按住投篮键也会在绿区替你松手；街球之王切入可以和别的打法一起选；高级功能有更新。已装 3.x 的用户在软件内更新即可。

[3.1.2 更新清单](RELEASE-NOTES-3.1.2.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.1.2 安装包 SHA-256：

`6796716c673a08725151fa2f2bc2a40d190a563e5724f36f265e00255a3da281`

Mac 3.1.2 DMG SHA-256：

`29035c84d6a1de44a8ed4e3e08b089a33597c9c25dc539e963dcead29fd88c5a`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
