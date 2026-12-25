# MAN

MAN 正式客户端安装包与稳定频道更新清单。

## 下载

| 平台 | 当前版本 | 国内镜像 | GitHub 备用 |
| --- | --- | --- | --- |
| Windows 10/11 x64 | **3.1.0** | [下载安装包](https://dl.2kman.com/download/MAN-win-x64.exe) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.0/MAN-3.1.0-win-x64.exe) |
| macOS 13+ · Apple Silicon | **3.1.0** | [下载 DMG](https://dl.2kman.com/download/MAN-mac-arm64.dmg) | [备用下载](https://github.com/maxshiila/2kman-release/releases/download/v3.1.0/MAN-3.1.0-mac-arm64.dmg) |
| macOS Intel | 暂未提供 | — | — |

3.1.0 Windows 和 Mac 同步发布：自动任务也能用采集卡＋Titan 跑了（Windows，要第 9 版高级组件）；手柄插在 Titan 上时电脑键盘也能操作；采集卡有声音；自动延迟校准好就锁住，不再越调越晚；MT 三威胁突破修好不发球、走位刹不住；全新标志。已装 3.0.x 的用户在软件内更新即可。

[3.1.0 更新清单](RELEASE-NOTES-3.1.0.md) · [安装与使用教程](https://docs.2kman.com/guide/install/)

## 安装与更新

Windows 用户运行安装程序；如提示缺少 WebView2，按提示安装后再打开。已经安装 MAN 的用户可在应用内检查更新，或下载完整安装包覆盖安装；升级与默认卸载保留用户数据。首次运行若出现 SmartScreen 提示，可选择“更多信息 → 仍要运行”。

Mac 用户打开 DMG，将应用拖入 Applications。首次打开若被系统拦截，在“系统设置 → 隐私与安全性”中允许打开。

Windows 3.1.0 安装包 SHA-256：

`a227f51b3088646c143d813f13f1aad4a3646d5568a2acd9cdb6b3738d4eb1c8`

Mac 3.1.0 DMG SHA-256：

`90e8a7c0360c9f01d69bfa4b617fb6b053f2a522cfd35662c9bcc6bb2f23502d`

仓库保留最近三版 Release 和更新说明；`latest.json` 是客户端信任根验签的稳定频道清单。安装包存放在 Releases，不提交进源码历史。
