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

```bash
SUBSCRIPTION_PASSWORD=your_secure_subscription_password_here
```
用于访问 V2Ray 订阅 URL 的密码。必须至少 16 个字符长并包含大写字母和数字。如果少于 16 个字符，将使用 SHA-256 随机生成。例如 `http://localhost:5000/$SUBSCRIPTION_PASSWORD/subscription`，客户端将使用此 URL。

```bash
TUNNEL_URLS=vless://,vmess://
```
逗号分隔的 V2Ray URL 列表。每个 URL 应该是符合[节点要求](V2Ray.zh.md#入站要求)的有效 VLESS 或 VMess URL。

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

配置基本设置后，您可以添加提供商特定的配置。有关如何配置每个隧道提供商的详细信息，请参阅[提供商文档](Providers.zh.md)。

### 日志配置

默认情况下，应用程序将记录到控制台以及项目根目录中的 `app.log`。
```bash
# 日志级别
LOG_LEVEL=INFO

# 日志文件路径
LOG_FILE=app.log
```

完成配置后，查看 [V2Ray 设置](V2Ray.zh.md)来设置您的 V2Ray 节点，或查看[隧道提供商](Providers.zh.md)来配置隧道提供商。

---

## 🌍 语言版本

- **[English](Configuration.md)** - English version
- **[中文](Configuration.zh.md)** - 中文版本（当前页面）
