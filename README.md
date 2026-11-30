# 镜 · jinror

镜（jinror）是一款使用自托管中继的远程桌面工具。通过 Windows 电脑端或安卓手机端连接已配对并授权的 Windows 电脑，也可以在 Web 界面管理中继和设备。

项目正在开发维护中。

## 下载

[下载最新版与查看更新说明](https://github.com/xiaoshuo6019/jinror/releases/latest)

| 平台 | 安装方式 |
| --- | --- |
| Windows 电脑端 | 下载并解压 ZIP，进入 `jinror` 文件夹运行 `jinror.exe` |
| 安卓手机端 | 下载 APK 并安装，可覆盖安装历史同签名版本 |

## 软件界面

点击截图查看原图。Web 设备页使用演示数据。

### Windows 电脑端 · 中继设置

[![Windows 电脑端中继设置](screenshots/windows.png)](screenshots/windows.png)

### Web · 中继设备管理

[![Web 中继设备管理](screenshots/web.png)](screenshots/web.png)

### 安卓手机端 · 设置

<a href="screenshots/android.png"><img src="screenshots/android.png" width="320" alt="安卓手机端设置"></a>

## 开始使用

1. 在 NAS 或服务器部署中继，准备客户端能访问的 HTTPS 地址。
2. 在 Windows 和安卓客户端填写中继地址，分别使用管理员生成的一次性加入码。
3. 在控制端与目标 Windows 电脑配对，双方确认安全校验词。
4. 在被控电脑启用 Windows 远程桌面并授权，再从设备列表发起连接。
