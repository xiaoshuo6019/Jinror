# 镜 · Jinror

镜（Jinror）是一款通过自托管云镜平台使用的远程桌面工具。Windows 客户端支持账号设备管理和六位码临时远控；云镜 Web 用于管理员维护账号、设备及临时通道。


## 软件界面

点击截图查看原图。Windows 与 Web 为隔离示例环境，设备及账号均为示例；Web 设备为隔离测试账号下的示例设备。Android 1.x截图来自独立模拟器；旧版历史截图另行保留。

### Windows · 云镜与设备

[![Windows 云镜与设备设置](screenshots/windows.png)](screenshots/windows.png)

### Windows · 无损快捷开关与登陆设置

[![Windows 无损快捷开关](screenshots/windows-lossless.png)](screenshots/windows-lossless.png)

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

当前正式版：**Windows 1.0.15 / Android 1.0.0 / 云镜 1.0.3**。安卓版已加入云镜1.x账号和临时远控入口，用于控制Windows电脑。

**旧0.x迁移到账号版需全新安装，先备份保留旧资料。Windows完整ZIP请解压到新文件夹；已有1.x可使用程序内“导入ZIP／安装并重启”，安装会断开当前连接，完成后重新连接。已有1.x云镜更新到1.0.3时，备份并保留原配置和资料卷，更新镜像后重新创建容器。**

| 组件 | 下载与安装 |
| --- | --- |
| Windows 1.0.15 · x64 | 在[正式版发布页](https://github.com/xiaoshuo6019/Jinror/releases/latest)下载 windows-1.0.15.zip，完整解压到新文件夹，进入 jinror 运行 jinror.exe |
| Android 1.0.0 · ARM64 / x86-64 | 在[Android 1.0.0 所在发布页](https://github.com/xiaoshuo6019/Jinror/releases/tag/v1.0.13)下载 jinror-1.0.0.apk；本次不重编，旧0.x资料不迁移 |
| 云镜 1.0.3 · AMD64 / ARM64 | 使用[完整在线部署 YAML](compose.cloud-1.x.yaml)拉取镜像；本次 Windows 发布不附云镜离线包 |

[查看本次更新清单](https://github.com/xiaoshuo6019/Jinror/releases/tag/v1.0.15) · [查看新版安装说明](docs/install-1.x.md)

设备改名需要将云镜更新到1.0.3；YAML、环境变量和资料卷保持原设置。Android沿用1.0.0原安装包。

## 本次更新

- Windows 1.0.15：主界面“性能模式”一行，在“清晰”左侧增加默认关闭的无损快捷开关，与原设置页同步；作用于本机被控，开启需管理员确认，调整后需重连。
- Windows 1.0.15：“本机连接该设备”入口改为“登陆设置”，连接前可选择只保存 Windows 账号，或同时保存账号和密码，后者由内嵌远程桌面自动提交登录。清空密码后保存可恢复只记账号。
- 密码仅在本机加密保存，按平台、账号、设备及公钥隔离；保留 Windows 认证、NLA、证书确认和被控端授权。远端强制重新认证或使用外部远程桌面时，仍可能需要手工登录。
- 只改上述区域及必要逻辑，主界面原布局和滚动策略保持，常规 920×560 窗口不新增滚动条。Android继续1.0.0，云镜继续1.0.3，本次不重编。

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
