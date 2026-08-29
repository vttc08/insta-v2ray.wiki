# 配置指南

本指南介绍如何使用环境变量和配置文件配置 Insta-V2Ray。

## 环境变量概述

Insta-V2Ray 使用环境变量进行配置。在项目根目录中创建一个 `.env` 文件。

## 基本配置

示例配置文件 `.env.example` 包含所有必需和可选设置。将其复制到 `.env` 并根据需要编辑。

### 必需设置

```bash
API_PASSWORD=your_secure_api_password_here
```
用于前端访问 API 的密码，例如 `http://localhost:5000/$API_PASSWORD/...`

此外，这也是访问 Web 控制面板所使用的密码。

```bash
SUBSCRIPTION_PASSWORD=your_secure_subscription_password_here
```
用于访问 V2Ray 订阅 URL 的密码。必须至少 16 个字符长并包含大写字母和数字。如果少于 16 个字符，将使用 SHA-256 随机生成。例如 `http://localhost:5000/$SUBSCRIPTION_PASSWORD/subscription`，客户端将使用此 URL。

```bash
TUNNEL_URLS=vless://,vmess://
```
逗号分隔的 V2Ray URL 列表。每个 URL 应该是符合[节点要求](V2Ray.zh#入站要求)的有效 VLESS 或 VMess URL。

```bash
FLASK_SECRET_KEY=your_random_secret_key_here
```
用于会话加密和 CSRF 保护。使用 Python 生成随机密钥：
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### 可选设置

```bash
# 开发/生产模式
MODE=production  # 或 development, dev, debug, test

# 二进制文件路径（默认：相对于项目根目录的 ./bin）
BIN_PATH=./bin

# 日志级别
LOG_LEVEL=INFO  # DEBUG, INFO, WARNING, ERROR, CRITICAL
```

### 提供商特定设置

配置基本设置后，您可以添加提供商特定的配置。有关如何配置每个隧道提供商的详细信息，请参阅[提供商文档](Providers.zh)。

#### 提供商过期/保活

应用程序支持为隧道提供商设置过期时间和保活间隔。默认情况下，提供商在 8 小时（28800 秒）后过期，没有保活机制。

- 过期：隧道在被自动终止前保持活跃的秒数
- 保活：应用程序重启隧道以保持活跃的秒数，如果提供商限制会话持续时间，这很有用

在 `.env` 文件中使用以下格式：
```bash
PROVIDERCLASS_KEEPALIVE=3600  # 例如 1 小时
PROVIDERCLASS_EXPIRE=28800     # 例如 8 小时
```
将 `PROVIDERCLASS` 替换为代码库中定义的提供商实际类名（对于手动创建的提供商）。目前，存在这些提供商类：`Pinggy`、`Cloudflare`、`Tailscale`、`LocalTunnel`、`Zrok`。

如果未设置值，将使用默认值。如果值设置为 `0`，则禁用该功能。在上面的例子中，应用程序将每小时重启隧道，并在 8 小时后关闭它。

> 警告：虽然保活可以帮助维持活跃隧道并绕过提供商限制，但一些提供商可能会因保活使用而封禁用户。请谨慎使用。不设置过期的隧道会导致重度资源消耗。

### 日志配置

默认情况下，应用程序将记录到控制台以及项目根目录中的 `app.log`。
```bash
# 日志级别
LOG_LEVEL=INFO

# 日志文件路径
LOG_FILE=app.log
```

完成配置后，查看 [V2Ray 设置](V2Ray.zh)来设置您的 V2Ray 节点，或查看[隧道提供商](Providers.zh)来配置隧道提供商。

### 自定义前端配置

默认情况下，Insta-V2Ray 在访问根 URL 时会显示 Cloudflare 未授权页面。

![alt text](image-8.png)

要自定义前端，您可以创建自己的 HTML 文件并将它们放在 `templates/` 目录中，并在 `.env` 文件中将 `CUSTOM_FRONTEND` 变量设置为 `true`。请将 `templates/index.html` 替换为您自己的单页 HTML 文件。

```bash
CUSTOM_FRONTEND=true
```

> 注意：不支持链接本地 CSS 样式表和 JavaScript 文件，您需要将资源包含在 HTML 中。

---

## 🌍 语言版本

- **[English](Configuration)** - English version
- **[中文](Configuration.zh)** - 中文版本（当前页面）
