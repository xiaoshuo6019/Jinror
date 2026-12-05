# 镜 · Jinror

镜（Jinror）是一款通过自托管云镜平台使用的远程桌面工具。Windows 客户端支持账号设备管理和六位码临时远控；云镜 Web 用于管理员维护账号、设备及临时通道。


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

当前正式版：**Windows 1.0.16 / Android 1.0.0 / 云镜 1.0.3**。安卓版已加入云镜1.x账号和临时远控入口，用于控制Windows电脑。

**旧0.x迁移到账号版需全新安装，先备份保留旧资料。Windows完整ZIP请解压到新文件夹；已有1.x可使用程序内“导入ZIP／安装并重启”，安装会断开当前连接，完成后重新连接。已有1.x云镜更新到1.0.3时，备份并保留原配置和资料卷，更新镜像后重新创建容器。**

| 组件 | 下载与安装 |
| --- | --- |
| Windows 1.0.16 · x64 | 在[正式版发布页](https://github.com/xiaoshuo6019/Jinror/releases/latest)下载 windows-1.0.16.zip，完整解压到新文件夹，进入 jinror 运行 jinror.exe |
| Android 1.0.0 · ARM64 / x86-64 | 在[Android 1.0.0 所在发布页](https://github.com/xiaoshuo6019/Jinror/releases/tag/v1.0.13)下载 jinror-1.0.0.apk；本次不重编，旧0.x资料不迁移 |
| 云镜 1.0.3 · AMD64 / ARM64 | 使用[完整在线部署 YAML](compose.cloud-1.x.yaml)拉取镜像；本次 Windows 发布不附云镜离线包 |

[查看本次更新清单](https://github.com/xiaoshuo6019/Jinror/releases/tag/v1.0.16) · [查看新版安装说明](docs/install-1.x.md)

设备改名需要将云镜更新到1.0.3；YAML、环境变量和资料卷保持原设置。Android沿用1.0.0原安装包。

## 本次更新

- Windows 1.0.16：优化完整包体积，从104.55MiB降至77.67MiB，减少25.71%；保留独立升级、安装重启和失败恢复。
- 任务栏入口分别显示“镜 v1.0.16 主界面”和“镜 v1.0.16 远程窗口”，便于区分；窗口内电脑名及目标名称保留。
- 主界面“无损”快捷开关已按用户选择移除，避免把本机被控策略误解为当前远程画质；本机无损设置仅在设置页保留，远程窗口仍显示远端电脑回报的状态。
- 保留1.0.15的登陆设置、账号密码选填保存和此前登录保持等修复，其余布局及原滚动规则保持。Android继续1.0.0，云镜继续1.0.3，本次不重新发布。

## 日常使用

1. 在 NAS 或服务器全新部署云镜，配置客户端可访问的有效 HTTPS / WSS 地址。
2. 在被控电脑开启 Windows 系统远程桌面，并准备有远程登录权限的 Windows 账号。
3. 在两台 Windows 电脑的“设置 → 云镜与设备”填写同一平台地址并登录同一云镜账号，设备将自动出现。新账号注册需管理员先开放注册。
4. 在设备页选择电脑；可先进入“设备设置 → 登陆设置”保存 Windows 账号及选填密码，再点击连接。被控端可按设备设置无人值守：关闭需现场同意，开启免现场确认，Windows 登录验证仍保留。

## 临时远控

1. 双方填写同一个临时平台地址，无需登录云镜账号，也可由已登录用户参与。默认使用账号平台；取消“使用账号平台”后可单独填写，不会改动账号平台或退出账号。
2. 管理员在 Web 后台开放临时通道，默认 15 分钟，可修改时长。
3. 被控方生成六位一次性码，控制方输入，经过被控端现场同意及 Windows 登录后连接；断开重连需重新发码。
4. 临时通道到期后，已连接会话可继续，不能新建连接；管理员可一键断开所有临时连接。

安卓底栏为“设备 / 临时远控 / 设置”。在设备页登录云镜账号，或在临时远控页输入电脑提供的六位码。设置中的“云镜管理”使用手机浏览器打开管理员提供的完整HTTPS管理入口。

开发维护：xiaoshuo6019
