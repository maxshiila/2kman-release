# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **2.0.27** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.27/MAN-2.0.27-win-x64.exe) |
| macOS 13+ · Apple Silicon | **2.0.27** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v2.0.27/MAN-2.0.27-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

2.0.27 是 2.0 正式版的更新版本，Windows 和 Mac 同步发布：全新主界面，深色、浅色两套都重新设计；锁绿提前量放到首页，点开始 / 停止立刻有反应；PS5 可以单独更换主机 IP、不用重新配对；录屏一次一个文件夹，可选「录完打成压缩包」。已装 2.0.x 的用户在软件内更新即可。

[2.0.27 更新清单](RELEASE-NOTES-2.0.27.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 2.0.27 安装包 SHA-256：

`dd5f8ec270b7c06ddc3d579677ebc78f445cdd26dee63f08b4ec16c639852a7f`

Mac 2.0.27 DMG SHA-256：

`bf61e9f5686a867ba96fd79458a60652cae9625683ac40178483f5adecaf5f74`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
