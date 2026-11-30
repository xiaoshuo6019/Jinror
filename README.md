# 镜 · jinror

镜（jinror）是一款使用自托管中继的远程桌面工具。通过 Windows 电脑端或安卓手机端连接已配对并授权的 Windows 电脑，也可以在 Web 界面管理中继和设备。

## 下载

| 组件 | 下载与安装 |
| --- | --- |
| Windows 电脑端 | 从[客户端最新版](https://github.com/xiaoshuo6019/jinror/releases/latest)下载 ZIP，解压后进入 `jinror` 文件夹运行 `jinror.exe` |
| 安卓手机端 | 从[客户端最新版](https://github.com/xiaoshuo6019/jinror/releases/latest)下载 APK 安装，可覆盖安装同签名旧版 |
| 自托管中继 | 从 [GitHub Packages](https://github.com/xiaoshuo6019/jinror/pkgs/container/jinror-relay) 拉取 Docker 镜像，AMD64 和 ARM64 使用同一份 [Compose 文件](compose.pull.yaml) |

## 安装使用流程

1. **准备被控电脑。** 在要连接的 Windows 电脑上启用系统远程桌面，并准备有远程登录权限的 Windows 账号。
2. **部署中继服务。** 在 NAS 或服务器启动容器，配置客户端可访问的 HTTPS／WSS 地址。
3. **安装客户端并加入中继。** 在被控电脑和控制端安装「镜」。填写同一个中继地址，每台设备分别使用管理员发放的一次性加入码。
4. **配对电脑。** 在被控电脑创建配对码，控制端输入后，双方核对六个校验词并确认。
5. **连接远程桌面。** 在被控电脑的「镜」中允许配对设备发起请求，再从控制端的「设备」页点「连接」。

[查看完整安装使用指南](docs/install-and-pair.md)，含 Docker 命令、NAS 图形界面、首次管理登录和旧中继升级步骤。

## 软件界面

点击截图查看原图。Web 设备页使用演示数据。

### Windows 电脑端 · 中继设置

[![Windows 电脑端中继设置](screenshots/windows.png)](screenshots/windows.png)

### Web · 中继设备管理

[![Web 中继设备管理](screenshots/web.png)](screenshots/web.png)

### 安卓手机端 · 设置

<a href="screenshots/android.png"><img src="screenshots/android.png" width="320" alt="安卓手机端设置"></a>
