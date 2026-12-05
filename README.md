<a name="surfboard-tutorial"></a>

# Surfboard 使用教程

[查看 Eoht 原文](https://eoht.net/serve/antiwall/surfboard)

**Surfboard（冲浪板）** 是一款运行在 **Android** 系统上的代理客户端，采用 **Surge 风格的配置格式**，具体字段和协议以 Surfboard 文档为准；不能假定任意 Surge 完整配置都能无修改导入。

<a name="surfboard-get-subscription-url"></a>

## 获取订阅地址

登录机场用户中心，复制 **Surfboard 或与其兼容的 Surge 格式配置链接**。已有地址可直接[从 URL 导入配置](#surfboard-import-from-url)。

复制地址前可关闭浏览器自动翻译，避免链接被改写。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="surfboard-download"></a>

## Surfboard 客户端下载

<img src="https://i.eoht.net/logo/surfboard.webp" alt="" width="28"> [**Surfboard**](https://github.com/getsurfboard/surfboard/releases)

Android 平台代理工具，使用 Surge 风格配置，兼容范围以 Surfboard 文档为准。

支持的代理协议包括：

- Shadowsocks（SS）
- V2Ray（VMess）
- Trojan
- HTTP / HTTPS
- SOCKS5 / SOCKS5 over TLS

通过本文可完成 **客户端下载 → 订阅导入 → 节点选择 → 启动代理** 的完整流程。

| 核对项 | 说明 |
| --- | --- |
| 平台 | Android；最低系统要求与架构以发行包说明为准 |
| 版本范围 | 截图为既有界面示例；本次未逐版本安装实测，菜单以当前发行版为准 |
| 导入格式 | Surfboard 支持的 Surge 风格配置，非 Clash YAML |
| 权限 | 首次连接允许 VPN；扫描二维码时按需授权相机 |

配置章节与支持字段见 [Surfboard 官方配置说明](https://getsurfboard.com/docs/profile-format/overview/)。

<a name="surfboard-subscription-setup"></a>

## Surfboard 添加订阅

<a name="surfboard-add-profile"></a>

### 添加配置文件

点击软件主界面底部 **「配置」** 选项卡，点击右下角 **➕**，可看到以下四种导入方式：

- 扫描二维码导入
- 从文件导入
- 从零开始
- 从 URL 导入（推荐）

<img alt="Surfboard 添加配置文件" src="https://i.eoht.net/docs/20260105105213240.webp" width="500">

<a name="surfboard-import-qr-code"></a>

### 扫描二维码导入

在电脑端打开或保存机场提供的二维码图片。

进入 **配置 → ➕ → 扫描二维码导入**，扫描电脑屏幕上的二维码或从手机相册选择二维码图片即可完成导入。

<img alt="Surfboard 扫描二维码导入" src="https://i.eoht.net/docs/20260105105221266.webp" width="500">

<a name="surfboard-import-file"></a>

### 从文件导入

进入 **配置 → ➕ → 从文件导入**，选择本地配置文件即可。

<img alt="Surfboard 从文件导入" src="https://i.eoht.net/docs/20260105105228597.webp" width="500">

<a name="surfboard-create-profile-manually"></a>

### 从零开始

进入 **配置 → ➕ → 从零开始**，手动创建并编辑配置文件（不推荐新手使用）。

<img alt="Surfboard 从零开始" src="https://i.eoht.net/docs/20260105105236408.webp" width="500">

<a name="surfboard-import-from-url"></a>

### 从 URL 导入（推荐）

进入 **配置 → ➕ → 从 URL 导入**。

<img alt="Surfboard 从 URL 导入" src="https://i.eoht.net/docs/20260105105245712.webp" width="500">

在弹出的窗口中粘贴 **订阅链接**，点击导入。

<img alt="Surfboard 从 URL 导入订阅" src="https://i.eoht.net/docs/20260105105252931.webp" width="500">

导入成功后：

1. 进入 **配置** 页面
2. 点击右上角按钮更新订阅
3. 切换到 **代理** 选项卡
4. 选中本次导入的配置，并在代理策略组中选择可用节点；随后到仪表盘启动 VPN

<img alt="Surfboard 选择代理节点" src="https://i.eoht.net/docs/20260105105302350.webp" width="500">

<a name="surfboard-start-proxy"></a>

## 启动代理

切换到软件底部 **「仪表盘」** 选项卡，点击右下角 **▶ 按钮** 启动代理。

<img alt="Surfboard 启动代理" src="https://i.eoht.net/docs/20260105105310253.webp" width="500">

首次启动允许系统 VPN 请求。按钮变为计时器表示服务已启动，还需用目标网站和请求记录验证实际连接。

<a name="surfboard-troubleshooting"></a>

## 配置检查与故障排查

1. 导入后先查看配置解析结果；报未知字段或不支持协议时，对照官方字段说明，使用服务商提供的兼容配置，不把 Clash YAML 改扩展名后重试。
2. 检查当前生效配置和策略组节点，打开目标网站，在请求/日志记录中确认规则、DNS 和出口。
3. 下载失败时区分 URL/授权错误和网络问题；从二维码导入也应核对二维码内容是否真是兼容配置地址。
4. VPN 已运行却没有请求时，检查应用绕过设置和其他 VPN 冲突；有请求但失败时查节点、DNS 与命中规则。
5. 锁屏后断开可检查后台与电池策略。停用时在仪表盘停止连接，再确认普通网络恢复。
