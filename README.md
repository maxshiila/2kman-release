# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.0.3** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.3/MAN-3.0.3-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.0.3** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.3/MAN-3.0.3-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.0.3 是 3.0 的更新版本，Windows 和 Mac 同步发布：每一杆都准时松手，手一松就能投下一球；手动锁绿可以拉右摇杆投篮，新增自动延迟（默认关）；Titan 能自己选出手键；Xbox 串流不再自己断开；街球之王新增「挡拆变向」。已装 3.0.x 的用户在软件内更新即可。

[3.0.3 更新清单](RELEASE-NOTES-3.0.3.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.0.3 安装包 SHA-256：

`f075e945e79800605cf3e44cc9d5f44454b05b2b28823759b18bc14d55376532`

Mac 3.0.3 DMG SHA-256：

`25f3e39c8545acd2e568aa9fc2afaa32a040745a91ccfa9d6099c5c1887b6be4`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
