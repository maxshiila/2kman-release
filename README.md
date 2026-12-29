# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.1.1** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.1/MAN-3.1.1-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.1.1** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.1/MAN-3.1.1-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.1.1 Windows 和 Mac 同步发布：登录先用密码；手机扫码直接进操控台；授权到期会写清楚，充值续在原卡上；撤步投篮方向可以多选；设置新增开机启动和头像。已装 3.x 的用户在软件内更新即可。

[3.1.1 更新清单](RELEASE-NOTES-3.1.1.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.1.1 安装包 SHA-256：

`bbc4ceae3558c48dacf10c7f729ba8d2f3da7ca1a3e4e0bf4d7ce8f3efa737cf`

Mac 3.1.1 DMG SHA-256：

`0a9e5290f36db580f3166d490cb47037ff01e1a99ff1bcb9388fb28149f9c7ab`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
