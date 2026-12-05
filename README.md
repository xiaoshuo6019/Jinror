# 镜 · Jinror

镜（Jinror）是一款通过自托管云镜平台使用的远程桌面工具。Windows 客户端支持账号设备管理和六位码临时远控；云镜 Web 和 Android App 可用于管理员维护账号、设备及临时通道。


## 软件界面

点击截图查看原图。Windows 与 Web 为隔离示例环境，设备及账号均为示例；Web 设备为隔离测试账号下的示例设备。Android 1.x截图来自独立模拟器；旧版历史截图另行保留。

### Windows · 云镜与设备

[![Windows 云镜与设备设置](screenshots/windows.png)](screenshots/windows.png)

### Windows · 主界面与登陆设置

[![Windows 主界面](screenshots/windows-lossless.png)](screenshots/windows-lossless.png)

主界面已移除无损快捷开关，本机被控无损策略请在设置页调整。

[![Windows 登陆设置，密码选填](screenshots/windows-login.png)](screenshots/windows-login.png)

### Windows · 会话详情与断开时间

[![Windows会话详情与断开时间](screenshots/windows-session.png)](screenshots/windows-session.png)

### Windows · 临时远控

[![Windows 临时远控](screenshots/temporary.png)](screenshots/temporary.png)

### Windows · 独立临时平台

[![Windows临时平台地址开关](screenshots/temporary-platform-windows.png)](screenshots/temporary-platform-windows.png)

### Android 1.x · 账号与临时远控

<a href="screenshots/android-account-1.x.png"><img src="screenshots/android-account-1.x.png" width="320" alt="Android1.x账号设备页"></a> <a href="screenshots/android-temporary-1.x.png"><img src="screenshots/android-temporary-1.x.png" width="320" alt="Android1.x临时远控页"></a>

### 云镜 Web · 账号与设备

[![云镜 Web 账号与设备管理](screenshots/web.png)](screenshots/web.png)

### 云镜 Web · 修改设备名称

[![云镜修改设备名称](screenshots/web-device-rename.png)](screenshots/web-device-rename.png)

### Android · 旧版历史界面（不适用于 1.x）

<a href="screenshots/android.png"><img src="screenshots/android.png" width="320" alt="Android 旧版设置"></a>

## 正式版下载

当前正式版：**Windows 1.0.16 / Android 1.0.1 / 云镜 1.0.4**。安卓版支持在线电脑绿色标识、App 内原生云镜管理和预设 Windows 账号密码，用于控制 Windows 电脑。

**旧0.x迁移到账号版需全新安装，先备份保留旧资料。Windows完整ZIP请解压到新文件夹；已有1.x可使用程序内“导入ZIP／安装并重启”，安装会断开当前连接，完成后重新连接。已有1.x云镜更新到1.0.4时，备份并保留原配置和资料卷，更新镜像后重新创建容器。**

| 组件 | 下载与安装 |
| --- | --- |
| Windows 1.0.16 · x64 | 在[正式版发布页](https://github.com/xiaoshuo6019/Jinror/releases/latest)下载 windows-1.0.16.zip，完整解压到新文件夹，进入 jinror 运行 jinror.exe |
| Android 1.0.1 · ARM64 / x86-64 | 在[Android 1.0.1 所在发布页](https://github.com/xiaoshuo6019/Jinror/releases/latest)下载 jinror-1.0.1.apk；已有1.0.0可安装新版，旧0.x资料不迁移 |
| 云镜 1.0.4 · AMD64 / ARM64 | 使用[完整在线部署 YAML](compose.cloud-1.x.yaml)拉取镜像，或在正式版发布页下载 amd64-1.0.4.zip / arm64-1.0.4.zip |

[查看本次更新清单](https://github.com/xiaoshuo6019/Jinror/releases/tag/v1.0.16) · [查看新版安装说明](docs/install-1.x.md)

手机原生云镜管理需要配套云镜1.0.4；YAML、环境变量和资料卷保持原设置。Windows继续使用1.0.16原安装包。

## 本次更新

- Android 1.0.1：在线电脑以绿色突出显示；临时远控默认使用账号平台，不显示自动平台地址。
- “设备 → 详情 → 登陆设置”可在连接前保存 Windows 账号和选填密码；只记账号或账号密码一起保存，由用户选择。密码仅在手机本地加密保存，不上传云镜，证书确认与被控端授权保留。
- 云镜管理在 App 内完成。设备页可登录普通用户或管理员；管理员首次验证安全入口后复用当前账号，普通用户不能管理平台。
- 云镜 1.0.4：增加手机原生管理所需的管理员账号授权，退出、移除设备或修改管理员凭据后撤销相应权限。
- Windows 保持1.0.16原安装包，继续保留体积优化、任务栏区分和主页移除无损快捷开关等更新。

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
