# 镜 · jinror 安装使用指南

以「手机连接家用电脑」为例。家用电脑安装 Windows 版并保持运行，手机安装安卓端。用另一台 Windows 电脑控制时，两台电脑都安装 Windows 版。

## 1. 准备被控电脑

在被控电脑打开「Windows 设置 → 系统 → 远程桌面」，开启远程桌面，并确认登录账号有远程访问权限。Windows 10/11 专业版、企业版和教育版可以作为被控端。家庭版可作为控制端。详见[微软远程桌面说明](https://learn.microsoft.com/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access)。

## 2. 部署中继服务

中继运行在 NAS 或服务器上，负责设备上线、准入和转发。镜像发布在 [GitHub Packages](https://github.com/xiaoshuo6019/jinror/pkgs/container/jinror-relay)，以下示例固定使用 `ghcr.io/xiaoshuo6019/jinror-relay:0.6.7`，Docker 会选择 AMD64 或 ARM64 对应的镜像。

### 全新安装

1. 下载 [compose.pull.yaml](../compose.pull.yaml)，放到 NAS 或服务器的项目目录。示例使用宿主机和容器端口 `17070`，并将命名卷挂载到 `/data`。
2. 在该目录运行以下命令。使用 NAS 图形界面时，在 Docker 或容器管理器新建 Compose 项目，导入或粘贴同一份 YAML，再启动项目。

   ```sh
   docker compose -f compose.pull.yaml pull
   docker compose -f compose.pull.yaml up -d
   ```

3. 首次在可信内网访问 `http://<NAS 内网 IP>:17070/`。只有全新数据卷使用出厂初始账号 `jinror`、密码 `666`。按页面提示立即改密码，再到「管理设置 → 安全入口」设置入口。以后使用完整管理地址登录，例如 `https://relay.example.com/你的入口后缀/`。
4. 为客户端配置一个可访问的 HTTPS 域名和有效证书。反向代理转发至中继的 `17070`，保留 WebSocket Upgrade 和设备鉴权请求头，设置 `X-Forwarded-Proto: https` 并传递客户端地址 `X-Forwarded-For`。在 Compose 同目录的 `.env` 中，将中继实际看到的最后一跳代理 IP 填入 `JINROR_TRUSTED_PROXY_IPS`，再重建容器让配置生效。转发当前管理入口及其子路径，以及根路径下的 `/v1/` 和 `/healthz`。防火墙应限制 `17070` 只供内网或代理访问。
5. 从控制端和被控电脑访问 `https://relay.example.com/healthz`，确认返回 `Healthy`。再打开 `/v1/version` 确认实际中继版本为 `0.6.7`。示例域名换成你配置的域名。

### 更新已有中继

在原 Compose 项目把 `relay` 服务的镜像改为 `ghcr.io/xiaoshuo6019/jinror-relay:0.6.7`。沿用已有端口、环境变量、HTTPS 代理和原 `/data` 挂载，然后在原项目中执行：

```sh
docker compose pull relay
docker compose up -d relay
```

保留原数据卷，避免执行 `docker compose down -v`。更新后继续使用原管理员账号、管理入口和现有设备资料。

## 3. 安装客户端并加入中继

1. 在[客户端发布页](https://github.com/xiaoshuo6019/jinror/releases/latest)下载 Windows ZIP 和安卓 APK。Windows 完整解压后运行 `jinror.exe`，安卓打开 APK 并按系统提示安装。
2. Windows 打开「设置 → 中继」，安卓打开「设置 → 中继配对」。两端填写同一个中继 HTTPS／WSS 地址，例如 `https://relay.example.com`，并保存。安卓管理员登录单独填写完整 HTTPS 管理入口。
3. 管理员在 Web「管理设置 → 邀请码」点「生成一次性邀请码」。每台设备使用各自的加入码，在 Windows 的中继准入区或安卓的「加入中继服务」中点击「加入此中继」，等候成功提示。中继连接成功后，还需要完成这一步才能获得设备准入。

## 4. 配对电脑

1. 在被控 Windows 的「首次配对 → 创建配对码」创建配对码。
2. 安卓在「设置 → 中继配对 → 加入电脑」输入该配对码。用另一台 Windows 电脑控制时，在其「首次配对 → 输入配对码」提交请求。
3. 在被控电脑同意请求。双方逐项核对六个校验词及顺序，一致后各自确认。配对完成后，目标电脑出现在控制端的「设备」页。

## 5. 发起远程桌面连接

1. 在被控电脑的「镜」中打开「设置 → 远程桌面」，勾选「允许已配对设备请求远程桌面」。
2. 确认两端已连接中继。Windows 如显示离线，点击左侧「软件上线」。
3. 在控制端的「设备」页选择目标电脑并点「连接」。被控电脑按已配置的授权方式确认请求，再用被控电脑的 Windows 账号登录。

以后连接时，可直接从「设备」页选已配对电脑。Web 界面用于管理中继、设备和邀请码。远程桌面连接由 Windows 或安卓客户端发起。
