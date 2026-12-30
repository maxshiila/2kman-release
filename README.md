# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.1.3** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.3/MAN-3.1.3-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.1.3** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.3/MAN-3.1.3-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.1.3 Windows 和 Mac 同步发布：修好更新完不会自己打开、接管按 Enter 会关掉；称霸赛对面进球后不再五秒违例，一回合只呼叫一次战术，战术可以勾几个随机叫，「补齐三星」会自己去找缺星的球队；打开、关闭和更新换了新动画；高级功能有更新。已装 3.x 的用户在软件内更新即可。

[3.1.3 更新清单](RELEASE-NOTES-3.1.3.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.1.3 安装包 SHA-256：

`7de38927b2b51ce9e4d453660bb7cc914ff76e332f0ceeae8ef69ff787ed2ce9`

Mac 3.1.3 DMG SHA-256：

`5006ee6511fde4113f8552c32009903aad2d4875591f44573cd1e928ac25d1e5`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
