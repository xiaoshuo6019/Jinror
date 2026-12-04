# 镜 Windows 1.0.13 / Android 1.0.0 / 云镜 1.0.2 安装说明

## 先看安装要求

**本次为全新账号版本，不支持旧版直接升级或覆盖安装。Windows 完整软件包请解压到新文件夹后运行；旧0.x云镜需全新部署，已有1.0.2无需变动。旧版数据请先备份保留，新旧版本分别存放。**

- 云镜使用独立部署目录与全新空白数据卷。旧版配对、账号及登录资料不迁移；请先备份旧部署，不要直接复用旧数据卷，也不要为安装新版而删除旧资料。
- Windows 请先在旧程序中点击“退出程序”，再运行新文件夹中的完整软件包；不要单独复制 EXE 或覆盖旧目录。
- Android 1.0.0已加入云镜1.x账号与临时远控入口，下载新版APK安装。旧0.x配对与登录资料不迁移；请重新填写平台地址并登录。安卓用于控制Windows电脑，不能生成被控码。浏览器远程桌面仍未提供。
- 已部署云镜1.0.2的用户，本次无需更新服务端或修改YAML；以下部署步骤供首次安装或从旧0.x迁移使用。

## Windows 1.0.13会话显示

- 会话结束后显示灰色“已断开”，恢复可连接状态；设备在线／离线独立显示。
- 断开日期时间固定到秒，刷新和切换主题不会改变。该显示保留在当前在线客户端中，新连接时清除，重启或重新上线不恢复。
- 控制端会话栏与本机连接记录共用结束时间；被控端记本机收到结束事件的时间，两台电脑时钟可能不同。
- 会话详情行距统一，时间与流量分列，连接记录和清零统计同排；较长内容可滚动，底部提示独立保留。
- Android 1.0.0、云镜1.0.2和部署YAML均沿用原版，本次无需重新部署云镜。

## 云镜在线部署（完整 YAML）

[下载在线部署 YAML](../compose.cloud-1.x.yaml) · [直接下载原文件](https://raw.githubusercontent.com/xiaoshuo6019/jinror/main/compose.cloud-1.x.yaml)

电脑和 ARM64 NAS 使用同一份文件，由 Docker 自动选择架构。以下是完整内容，可下载使用，也可直接粘贴到 NAS 的 Compose 项目中。在线版使用完整 GHCR 地址和 pull_policy: always；离线包的 never 配置仅用于已导入本地镜像的离线部署。

~~~yaml
name: yunjing100
services:
  platform:
    image: ghcr.io/xiaoshuo6019/jinror-relay:latest
    pull_policy: always
    environment:
      ASPNETCORE_HTTP_PORTS: "17070"
      ASPNETCORE_ENVIRONMENT: Production
      JINROR_RELAY_DATA_DIR: /data
      JINROR_ADMISSION_MODE: Required
      JINROR_ADMIN_PATH: ${JINROR_ADMIN_PATH:-}
      JINROR_TRUSTED_PROXY_IPS: ${JINROR_TRUSTED_PROXY_IPS:-}
    ports:
      - "${YUNJING_PORT:-17070}:17070"
    restart: unless-stopped
    init: true
    read_only: true
    volumes:
      - cloud_data_v1:/data
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
volumes:
  cloud_data_v1:
~~~

### 首次部署步骤

1. 按上面的安装要求备份旧平台，使用独立项目和全新空白资料卷。该模板保留项目名 yunjing100；若同名旧项目已存在，需先处理项目隔离，不能仅换目录就认为资料已隔离。旧服务仍占用17070端口时，先在备份后停止旧服务或另选对外端口。
2. 将在线 YAML 保存为 compose.cloud-1.x.yaml。可信代理地址在项目环境变量 JINROR_TRUSTED_PROXY_IPS 或同目录 .env 中填写，只填直接连入云镜的最后一级代理精确 IP；直连时可留空。端口默认17070，管理入口可留空。
3. 在新部署目录运行：

~~~sh
docker compose -f compose.cloud-1.x.yaml pull platform
docker compose -f compose.cloud-1.x.yaml up -d
~~~

NAS 图形界面用户：下载或粘贴上面的完整 YAML，配置实际代理地址，选择拉取镜像并创建新项目。对外仍需有效 HTTPS/WSS 和支持 WebSocket 的反向代理。

### latest 与旧镜像

本次发布的 latest 对应云镜1.0.2；以后 latest 会随新发布变化。需要固定本次版本时，仅将 image 行末尾的 :latest 换成 :1.0.2，保留 pull_policy: always。拉取新镜像并不会自动替换已运行容器；网页仍是旧版本时，还需确认项目是否重新创建了容器。

本页提供的是云镜1.x配置。仓库原 compose.pull.yaml 属于旧0.x部署，不作为本账号版的安装文件。不要把旧版资料卷直接用于本次全新安装。

## 云镜离线部署

1. 在[正式版发布页](https://github.com/xiaoshuo6019/jinror/releases/tag/v1.0.13)选择架构：普通 x86-64 NAS / 服务器使用 amd64-1.0.2.zip，ARM64 设备使用 arm64-1.0.2.zip。
2. 解压完整离线包到新部署目录，保留配套 compose.yaml、.env.example 和安装说明。
3. 先备份、隔离同名旧项目与旧数据卷，再在新部署环境导入镜像：

~~~sh
docker load -i image.tar
~~~

4. 根据实际网络需要，将 .env.example 复制为 .env，确认对外端口、管理入口与可信代理。默认端口 17070；反向代理必须支持 WebSocket，并提供有效 HTTPS / WSS。可信代理只填写直接连入云镜的最后一级代理的精确 IP。
5. 确认当前项目使用全新空白数据卷后启动：

~~~sh
docker compose up -d
~~~

配套 Compose 保留原项目名、端口、环境变量和数据卷设置，仅将镜像版本调整为 1.0.2。请勿直接在旧项目目录执行覆盖更新；NAS 图形界面中的项目与资料隔离方式请按自己的环境确认。本说明不会自动清空旧资料。

## 首次管理与账号连接

1. 在浏览器打开云镜平台地址。初始管理员为 jinror / 666，请首次登录后立即修改；新管理员密码至少 8 位，并满足大小写字母和符号要求。
2. 管理员可单独控制账号注册和临时通道。关闭注册只阻止新账号创建，不影响已有账号登录。
3. 在 Windows 客户端打开“设置 → 云镜与设备”，输入平台地址。可省略 https://；若使用非默认 HTTPS 端口，请同时填写实际对外端口。输入停止后会自动检测。
4. 登录同一云镜账号后，两台电脑自动出现在设备页；新账号需管理员开放注册后创建。
5. 被控电脑需开启 Windows 系统远程桌面，并准备有远程登录权限的 Windows 账号。选择设备点击“连接”。

“该设备连接本机”的无人值守关闭时需本机现场同意，开启后该设备免现场确认；“本机连接该设备”可以预填对方 Windows 用户名。Windows 登录验证仍然保留。显示参数会自动记住最近一次设置。

## 临时远控

双方可登录或不登录云镜账号，必须使用同一个临时平台地址。Windows在临时页点击“临时平台”；安卓在临时页直接设置地址。默认使用账号平台，关闭“使用账号平台”后可单独填写，修改后安全保存，不改账号平台、不退出账号。若已有远控会话，先结束会话再切换。

1. 管理员在电脑或手机浏览器开放临时通道，每次默认 15 分钟，可修改。
2. 被控方进入“临时远控”，点击“生成一次性码”，将六位码提供给本次协助者。
3. 控制方输入六位码并点击“临时连接”；被控端需现场同意，之后仍需 Windows 登录。
4. 连接码使用后失效，断开重连需重新生成。通道到期阻止新连接，已经建立的会话可以继续。
5. 管理员可一键关闭并断开所有临时连接。

![临时远控示例](../screenshots/temporary.png)

## Android 1.0.0

1. 下载 jinror-1.0.0.apk。包名与历史签名保持一致，本包包含ARM64和x86-64，最低Android8.0。旧0.x资料不迁移。
2. 在“设备”页填写账号平台地址并登录；注册未开放时按钮置灰，已有账号仍可登录。
3. 临时远控无需退出账号：填写双方共同使用的临时平台地址，输入Windows被控端提供的六位码，现场同意后按原流程进行Windows登录。
4. 临时连接失败或结束后恢复原账号连接；独立地址与开关下次打开继续使用。
5. “设置→云镜管理”中填写管理员提供的完整HTTPS管理入口，使用手机浏览器打开。

Android1.0.0发布时已检查正式APK在独立Android35 x86-64模拟器中的新页面、HTTPS平台切换、错误处理和资料恢复；未将其表述为实体ARM手机、真实跨网画面/键鼠、完整升级或长连接验收。

## 管理界面

Web 管理页集中显示账号与设备，在线设备名称及状态文字标绿。当前会话可以展开查看与断开，操作记录在设置页查看。设置六张卡片紧凑排列，主背景随主题颜色与深浅模式变化，手机网页保持原有风格。

Web 远控为预留入口，本版未提供浏览器远程桌面。

[回到首页查看新版界面](../README.md#软件界面) · [本次更新清单](https://github.com/xiaoshuo6019/jinror/releases/tag/v1.0.13)
