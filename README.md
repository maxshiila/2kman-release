# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.0.0** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.0/MAN-3.0.0-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.0.0** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.0.0/MAN-3.0.0-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.0.0 是新的大版本，Windows 和 Mac 同步发布：投篮条支持自动识别、直线条和箭头条，PS5 / Xbox 出厂延迟统一为 48 毫秒；Windows 上 PS5 / Xbox 默认硬件解码，画面更顺、更跟手；称霸赛新增每日挑战（测试版）、捍卫地盘和多种防守战术；手动串流新增健身房节奏辅助。已装 2.0.x 的用户在软件内更新即可。

[3.0.0 更新清单](RELEASE-NOTES-3.0.0.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.0.0 安装包 SHA-256：

`7081d869d1423c0b88181d781a8d6f5060298d4f53aa889bf9febc9b170dbda0`

Mac 3.0.0 DMG SHA-256：

`7b9880cbc1d04f2081985b356656a7e2da00a72aa6c5ae0769303fb932a3c700`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
