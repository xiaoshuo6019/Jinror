# 镜 · Jinror

镜（Jinror）是一款通过自托管云镜平台使用的远程桌面工具。Windows 客户端支持账号设备管理和六位码临时远控；云镜 Web 和 Android App 可用于管理员维护账号、设备及临时通道。


## 新版界面预览 · 1.1.3

以下为已审核的新版界面设计原图，账号、设备、文件和传输数据均为示例。点击图片可查看原图。1.1.3 尚未公开发布，当前正式安装包为 1.1.2。

### Windows

| 远程协助 | 文件互传 |
|:---:|:---:|
| [![Windows · 远程协助](screenshots/release-1.1.3/windows-assistance-light.png)](screenshots/release-1.1.3/windows-assistance-light.png) | [![Windows · 文件互传](screenshots/release-1.1.3/windows-transfer-dark.png)](screenshots/release-1.1.3/windows-transfer-dark.png) |

### 安卓手机

| 设备列表 | 文件互传 |
|:---:|:---:|
| <a href="screenshots/release-1.1.3/android-devices-light.png"><img src="screenshots/release-1.1.3/android-devices-light.png" width="320" alt="安卓手机 · 设备列表"></a> | <a href="screenshots/release-1.1.3/android-transfer-dark.png"><img src="screenshots/release-1.1.3/android-transfer-dark.png" width="320" alt="安卓手机 · 文件互传"></a> |

### 安卓平板

| 浮动键盘 | 横屏互传 |
|:---:|:---:|
| [![安卓平板 · 浮动键盘](screenshots/release-1.1.3/tablet-keyboard-light.png)](screenshots/release-1.1.3/tablet-keyboard-light.png) | [![安卓平板 · 横屏互传](screenshots/release-1.1.3/tablet-transfer-dark.png)](screenshots/release-1.1.3/tablet-transfer-dark.png) |

### 云镜

| 账号与设备 | 管理设置 |
|:---:|:---:|
| [![云镜 · 账号与设备](screenshots/release-1.1.3/cloud-users-light.png)](screenshots/release-1.1.3/cloud-users-light.png) | [![云镜 · 管理设置](screenshots/release-1.1.3/cloud-settings-dark.png)](screenshots/release-1.1.3/cloud-settings-dark.png) |

[图片索引与 SHA256](screenshots/release-1.1.3/manifest.json) · [图标许可](screenshots/release-1.1.3/lucide-LICENSE.txt)

## 正式版下载

当前正式版：**Windows 1.1.2 / Android 1.1.2 / 云镜 1.1.2**。安卓版支持在线电脑绿色标识、App 内原生云镜管理和预设 Windows 账号密码，用于控制 Windows 电脑。

**旧0.x迁移到账号版需全新安装，先备份保留旧资料。Windows完整ZIP请解压到新文件夹；已有1.x可使用程序内“导入ZIP／安装并重启”，安装会断开当前连接，完成后重新连接。已有1.x云镜更新到1.1.2时，备份并保留原配置和资料卷，更新镜像后重新创建容器。**

| 组件 | 下载与安装 |
| --- | --- |
| Windows 1.1.2 · x64 | 在[正式版发布页](https://github.com/xiaoshuo6019/Jinror/releases/latest)下载 windows-1.1.2.zip，完整解压到新文件夹，进入 jinror 运行 jinror.exe |
| Android 1.1.2 · ARM64 / x86-64 | 在[Android 1.1.2 所在发布页](https://github.com/xiaoshuo6019/Jinror/releases/latest)下载 jinror-1.1.2.apk；已有1.x可安装新版，旧0.x资料不迁移 |
| 云镜 1.1.2 · AMD64 / ARM64 | 使用[完整在线部署 YAML](compose.cloud-1.x.yaml)拉取镜像，或在正式版发布页下载 amd64-1.1.2.zip / arm64-1.1.2.zip |

[查看本次更新清单](https://github.com/xiaoshuo6019/Jinror/releases/tag/v1.1.2) · [查看新版安装说明](docs/install-1.x.md)

Windows 1.1.2 的本次协议支持配套云镜1.1.2；YAML、环境变量和资料卷保持原设置。手机原生云镜管理继续可用。

## 本次更新

- Windows 和安卓手机、平板支持 2560 × 1440 远程桌面；Windows 可为单台电脑保存，也可设置全局默认值。
- 安卓设备页支持唤醒同账号下已配置的离线 Windows 电脑，发送请求后分别确认上线结果。
- 云镜管理页适配桌面和手机，支持深浅色、账号与设备、当前会话、设置、中转异常和操作记录。
- Windows 电脑间的独立文件互传继续保留；手机、平板与 Windows 双向互传随 1.1.3 新版预览展示，当前公开的 1.1.2 尚未开放移动端互传。

## 日常使用

1. 在 NAS 或服务器全新部署云镜，配置客户端可访问的有效 HTTPS / WSS 地址。
2. 在被控电脑开启 Windows 系统远程桌面，并准备有远程登录权限的 Windows 账号。
3. 在两台 Windows 电脑的“设置 → 云镜与设备”填写同一平台地址并登录同一云镜账号，设备将自动出现。新账号注册需管理员先开放注册。
4. 在设备页选择电脑；可先进入“设备设置 → 登陆设置”保存 Windows 账号及选填密码，再点击连接。被控端可按设备设置无人值守：关闭需现场同意，开启免现场确认，Windows 登录验证仍保留。

## 临时远控

1. 双方填写同一个临时平台地址，无需登录云镜账号，也可由已登录用户参与。默认使用账号平台；取消“使用账号平台”后可单独填写，不会改动账号平台或退出账号。
2. 管理员在 Web 后台或手机 App 的云镜管理中开放临时通道，默认 15 分钟，可修改时长。
3. 被控方生成六位一次性码，控制方输入，经过被控端现场同意及 Windows 登录后连接；断开重连需重新发码。
4. 临时通道到期后，已连接会话可继续，不能新建连接；管理员可一键断开所有临时连接。

安卓底栏为“设备 / 临时远控 / 设置”。在设备页登录云镜账号，或在临时远控页输入电脑提供的六位码。设置中的“云镜管理”使用 App 原生界面；管理员在设备页登录后，首次输入完整 HTTPS 安全入口即可管理，无须再输入一遍管理账号密码。普通用户仍可正常查看自己的设备和连接电脑。

开发维护：xiaoshuo6019
