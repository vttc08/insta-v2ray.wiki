# 安装指南

本指南介绍如何在各种平台上安装 Insta-V2Ray。

## 系统要求

- **Python 运行时**（推荐 Python 3.10+）
- **操作系统：** Linux、macOS、Docker（稍后支持）
- **网络：** 隧道提供商所需的互联网连接，本 wiki 假设 V2Ray 家庭服务器不在恶意网络后面
- **V2Ray 节点：** 运行中的本地 V2Ray 服务器（如需要，请参见 [V2Ray 配置](V2Ray.zh)）

## 安装方法

### 方法 1：裸机/虚拟机/LXC/WSL

Windows 安装尚未测试，对于 Windows 用户，WSL 运行良好。需要 Python 运行时。

#### 1. 克隆仓库

```bash
git clone https://github.com/vttc08/insta-v2ray.git
cd insta-v2ray
```

#### 2. 安装 Python 依赖

```bash
# 使用 pip
pip install -r requirements.txt
```

#### 3. 设置配置

```bash
# 复制示例环境文件
cp .env.example .env
```

继续查看[配置说明](Configuration.zh)来设置 `.env` 文件。

#### 4. 安装隧道提供商二进制文件（可选）

[隧道提供商](Providers.zh)

如果您想使用特定的隧道提供商，可能需要手动安装二进制文件。没有这些文件，应用程序将只使用简单 SSH 隧道的提供商。

默认情况下，应用程序会在 `bin/` 目录中搜索二进制文件，这也可以在 `.env` 文件中配置。

#### 5. 配置 V2Ray 节点

如果您还没有设置 V2Ray 节点，请按照 [V2Ray 配置](V2Ray.zh)指南创建您的本地 V2Ray 服务器。

或者，也提供了一个带有硬编码配置的 `xray.json` 文件，在 `.env.example` 文件中有对应的 URL。

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
cp .env.example .env
xray -c xray.json &
```

#### 6. 运行应用程序
```bash
gunicorn --bind 0.0.0.0:5000 main:app
```

应用程序默认将在端口 5000 上启动生产服务器。假设您没有更改环境文件中的 API 密码，您可以在以下地址访问 Web 控制面板：
[http://localhost:5000/your_secure_api_password_here/dashboard](http://localhost:5000/your_secure_api_password_here/dashboard)

### 方法 2：Docker（即将推出）

Docker 支持计划在未来版本中提供。

完成安装后，您可以继续查看[配置指南](Configuration.zh)来设置环境变量和配置文件。

---

## 🌍 语言版本

- **[English](Installation)** - English version
- **[中文](Installation.zh)** - 中文版本（当前页面）
