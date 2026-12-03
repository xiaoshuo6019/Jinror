# 镜 · jinror

镜（jinror）是一款通过自托管云镜平台使用的远程桌面工具。Windows 客户端支持账号设备管理和六位码临时远控；云镜 Web 用于管理员维护账号、设备及临时通道。

## 正式版下载

当前正式版：**Windows 1.0.11 / 云镜 1.0.2**。Android 0.2.3 本次未更新。

**本次为全新账号版本，不支持旧版直接升级或覆盖安装。请重新部署云镜平台，并下载 Windows 完整软件包，解压到新文件夹后运行。旧版数据请先备份保留，新旧版本分别存放。**

| 组件 | 下载与安装 |
| --- | --- |
| Windows 1.0.11 · x64 | 在[正式版发布页](https://github.com/xiaoshuo6019/jinror/releases/latest)下载 windows-1.0.11.zip，完整解压到新文件夹，进入 jinror 运行 jinror.exe |
| 云镜 1.0.2 · AMD64 / ARM64 | 在[正式版发布页](https://github.com/xiaoshuo6019/jinror/releases/latest)下载对应架构的离线包，或从 [GitHub Packages](https://github.com/xiaoshuo6019/jinror/pkgs/container/jinror-relay) 拉取 1.0.2 镜像 |
| Android 0.2.3 · 旧版 | APK 本次未变，沿用原 0.x 中继与配对流程，不属于本次 1.x 账号版；[查看旧版指南](docs/install-and-pair.md) |

[查看本次更新清单](https://github.com/xiaoshuo6019/jinror/releases/tag/v1.0.11) · [查看新版安装说明](docs/install-1.x.md)

## 日常使用

1. 在 NAS 或服务器全新部署云镜，配置客户端可访问的有效 HTTPS / WSS 地址。
2. 在被控电脑开启 Windows 系统远程桌面，并准备有远程登录权限的 Windows 账号。
3. 在两台 Windows 电脑的“设置 → 云镜与设备”填写同一平台地址并登录同一云镜账号，设备将自动出现。新账号注册需管理员先开放注册。
4. 在设备页选择电脑并连接。被控端可按设备设置无人值守：关闭需现场同意，开启免现场确认，Windows 登录验证仍保留。

## 临时远控

1. 双方填写同一云镜平台地址，无需登录云镜账号，也可由已登录用户参与。
2. 管理员在 Web 后台开放临时通道，默认 15 分钟，可修改时长。
3. 被控方生成六位一次性码，控制方输入，经过被控端现场同意及 Windows 登录后连接；断开重连需重新发码。
4. 临时通道到期后，已连接会话可继续，不能新建连接；管理员可一键断开所有临时连接。

## 软件界面

点击截图查看原图。Windows 与 Web 为隔离示例环境，设备及账号均为示例；Web 设备在线数据为演示数据。Android 截图沿用原版。

### Windows · 云镜与设备

[![Windows 云镜与设备设置](screenshots/windows.png)](screenshots/windows.png)

### Windows · 临时远控

[![Windows 临时远控](screenshots/temporary.png)](screenshots/temporary.png)

### 云镜 Web · 账号与设备

[![云镜 Web 账号与设备管理](screenshots/web.png)](screenshots/web.png)

### Android · 旧版设置

<a href="screenshots/android.png"><img src="screenshots/android.png" width="320" alt="Android 旧版设置"></a>

开发维护：xiaoshuo6019
