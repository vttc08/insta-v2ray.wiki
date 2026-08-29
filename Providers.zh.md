# 提供商

本页面提供 Insta-V2Ray 支持的隧道提供商概述，包括设置说明和最佳实践。如果任何提供商出现问题，请参阅[故障排除](Troubleshooting.zh)页面以获取常见解决方案。

### 定义：
- **二进制文件存在**：提供商的二进制文件存在于以下位置之一：
    - Insta-V2Ray 安装目录的 `./bin/` 目录中
    - 系统的 PATH 中，可以通过名称调用
    - 任何位置，但在 `.env` 文件中指定了完整路径
- **二进制文件可执行**：运行 Insta-V2Ray 的用户可以执行该二进制文件。
    - 如果二进制文件不可执行，您需要使用以下命令更改其权限：
```bash
chmod +x /path/to/binary
```
- **二进制文件非零退出**：二进制文件在尝试启动或初始化隧道时返回非零退出代码
    - 这通常表示配置错误，例如授权未正确配置或您没有启动隧道的权限（例如达到限制）

### 比较表
将为每个提供商显示表格，列出以下信息：

**方法**：隧道建立方式及其要求
- Static Binary：包含所有依赖项的预构建二进制文件，可直接执行
- Repository CLI：需要从存储库安装的命令行界面，包括依赖项
- NodeJS Binary：需要安装 NodeJS 的基于 NodeJS 的二进制文件
- SSH：使用 OpenSSH 端口转发创建隧道

**隧道限制**：可以同时创建的隧道最大数量，使用风险自负，如果隧道提供商没有明确说明限制，将标记为 `n/a`，但这并不意味着没有限制，很可能限制未记录或未知，如果检测到过度使用，提供商可能会终止隧道。

**速度***：隧道的最大速度，* 表示这是在良好条件下测量的速度，速度可能因网络条件而异，通常会更低
- 📶 表示连接可能不可靠，不适合大量并发连接

速度测试使用 V2RayN 客户端的内置速度测试进行测量，可能不反映实际使用情况。测试设置：

![alt text](image-1.png)
- 客户端 PC <-> 提供商 <-> Insta-V2Ray 服务器 <-> V2Ray 节点（注意：客户端 PC 和 Insta-V2Ray 服务器位于同一台机器上）
- 客户端 PC 的 WAN 速度为下行 1000 Mbps 和上行 100 Mbps

**使用上限**：可以通过隧道传输的最大数据量，如果没有上限，将标记为 `AYOR`（At Your Own Risk，风险自负），一些提供商只提供非常有限的使用量和低至 kbps 的速度，这可能意味着这种隧道设置不适用于大量使用。

**匿名**：隧道提供商是否允许无需帐户或注册的匿名使用

**远程节点**：隧道提供商是否支持隧道运行在另一台服务器上的 V2Ray 节点。在提供商不支持远程节点的情况下，您可以使用 [SSH 隧道](V2Ray.zh#ssh-隧道)将端口转发到本地 V2Ray 节点。

## Cloudflare Tunnel

| 方法 | 隧道限制 | 速度* | 使用上限 | 匿名 | 远程节点 |
| --- | --- | --- | --- | --- | --- |
| Static Binary | n/a | ♾️ | AYOR | ✅ | ✅ |

Cloudflare Tunnel 提供最佳体验、最快速度和最可靠的连接。无需帐户或域名。如果使用自定义域名，可以创建永久隧道，但这不是必需的。

> 警告：将 Cloudflare Tunnel 用于此目的违反了 Cloudflare 的服务条款，使用风险自负。更多信息请参阅 [Cloudflare 服务条款](https://www.cloudflare.com/terms/)。

### 先决条件
- **Cloudflare 二进制文件** - 存在且可执行

### 环境变量
```bash
# Cloudflare 二进制文件路径或名称
CLOUDFLARE_BINARY='' 
```
这可以是完整路径或只是名称（如果在 PATH 中），默认是 `cloudflared`，假设二进制文件位于 ./bin/

```bash
CLOUDFLARE_EXTRA_ARGS='--region=us --protocol=quic'
```
传递给 Cloudflare 二进制文件的附加参数以进行自定义，完整选项列表可以在 [Cloudflare 文档](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/configure-tunnels/cloudflared-parameters/run-parameters/)中找到。

### 设置说明
1. 从 [Cloudflare 官方网站](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)下载 Cloudflare Tunnel 二进制文件，选择适合您的操作系统和架构的二进制文件。
2. 将二进制文件放在 Insta-V2Ray 安装目录的 `./bin` 目录中，如有必要重命名为 `cloudflared`，否则更新 `.env` 文件中的 `CLOUDFLARE_BINARY` 变量以指向正确的路径。

您也可以使用帮助脚本自动下载和安装二进制文件：
```bash
python -m helper.downloader cloudflared
```

## Zrok

| 方法 | 隧道限制 | 速度* | 使用上限 | 匿名 | 远程节点 |
| --- | --- | --- | --- | --- | --- |
| Static Binary | n/a | 10MB/s | 5GB/天 | ❌ | ✅ |

Zrok 是基于 OpenZiti 构建的解决方案，可以将本地服务公开到互联网，速度不错但不如 Cloudflare Tunnel。需要帐户。

> 虽然速度很快，但 Zrok 有 [每天 5GB 的限制](https://zrok.io/pricing/)，除非您的 V2Ray 节点有使用统计，当达到 Zrok 限制时，隧道会静默失败

### 先决条件
- **Zrok 二进制文件** - 存在且可执行，需要登录和授权来设置 `zrok` 二进制文件

### 环境变量
```bash
# Zrok 二进制文件路径或名称
ZROK_BINARY=''
```
这可以是完整路径或只是名称（如果在 PATH 中），默认是 `zrok`，假设二进制文件位于 ./bin/

### 设置说明
Zrok 已有一个[快速入门指南](https://docs.zrok.io/docs/getting-started/)，记录了开始使用 Zrok 的所有步骤。

如果您之前已经设置过 Zrok，二进制文件将配置存储在 `~/.zrok/`

1. 在 [Zrok](https://myzrok.io/) 上注册帐户。
2. 从他们的[文档](https://docs.zrok.io/docs/getting-started/#installing-the-zrok-command)下载 Zrok 二进制文件并复制到所需位置。
3. 登录到 [Zrok API 控制台](https://api.zrok.io/) 的 API 控制台，并按照快速入门指南获取令牌。
```bash
zrok enable your-token-here
```

您也可以使用帮助脚本下载 zrok 二进制文件；但是，您仍然需要手动登录：
```bash
python -m helper.downloader zrok
```

如果您在用户 TTY 或 tmux 会话之外运行此应用程序，应用程序和 Zrok 需要访问 `$HOME` 环境变量以及 TTY，否则 Zrok 将会失败。

## Tailscale (CLI)

| 方法 | 隧道限制 | 速度* | 使用上限 | 匿名 | 远程节点 |
| --- | --- | --- | --- | --- | --- |
| Repository CLI | 1* | 2MB/s📶 | AYOR | ❌ | ❌ |

> 如果 Insta-V2Ray 在 Docker 容器中运行，此方法不可行，Tailscale 系统二进制文件无法在容器中安装。如果 Insta-V2Ray 在容器中运行，您需要在 Docker 模式下使用 Tailscale，这将创建一个 Tailscale Docker 容器（尚不支持）。

> 使用 Tailscale funnel 时，域名将始终相同，例如 `your-hostname.your-tailnet.ts.net`

[Tailscale](https://tailscale.com/) 是一个使用 NAT 穿透连接 CG-NAT 后面设备的覆盖 VPN 网络。然而，Tailscale 的功能之一是 [funnels](https://tailscale.com/kb/1223/funnel)，它允许您将在设备上运行的服务暴露到公共互联网，接收方不需要客户端。

> 在 CLI 模式下使用 Tailscale 时，每个主机设备只能安装一个 Tailscale，因此每个主机只能有 1 个 funnel。这不是 Tailscale 的限制，而是安装方法的限制。Docker 模式可能允许多个 funnel，但尚不支持。

> 注意：Tailscale funnel 不可靠且速度慢，因为它使用 Tailscale 中继服务器。

### 先决条件
- **Tailscale 二进制文件/安装** - Tailscale 必须安装并在运行 Insta-V2Ray 的系统上运行，启动时也不能返回非零退出代码
- **Tailscale 帐户** - 您必须有 Tailscale 帐户并在运行 Insta-V2Ray 的系统上登录

### 设置说明
设置说明仅适用于不使用 Docker 的情况。
1. 在 [Tailscale](https://login.tailscale.com/start) 上创建 Tailscale 帐户。
2. 在您的系统上安装 Tailscale，按照适合您操作系统的 [Tailscale 安装指南](https://tailscale.com/download/linux)。
3. 启动 Tailscale 并通过运行以下命令验证您的帐户：
```bash
sudo tailscale up
```
  - 此命令将提示您访问 URL 来验证您的设备。
4. 验证后，通过运行以下命令检查 Tailscale 是否工作：
```bash
tailscale status
```

## LocalTunnel

| 方法 | 隧道限制 | 速度* | 使用上限 | 匿名 | 远程节点 |
| --- | --- | --- | --- | --- | --- |
| NodeJS Binary | n/a | 2MB/s 📶 | AYOR | ✅ | ❌ |

Localtunnel 是一个简单的 HTTP/TCP 隧道解决方案，使用 NodeJS 客户端创建到公共 URL 的隧道。它不如其他提供商可靠或快速，但仍然可以使用。不需要帐户或域名。

> Localtunnel 仅在 localhost 上工作，如果您的 V2Ray 节点在不同服务器上运行，需要使用 [SSH 隧道](V2Ray.zh#ssh-隧道)。

> 注意：Localtunnel 不够可靠，无法处理许多并发连接，速度也不如其他提供商。

### 先决条件
- **NodeJS 运行时** - 运行 Insta-V2Ray 的系统必须安装 NodeJS
- **Localtunnel 客户端** - 运行 Insta-V2Ray 的系统必须全局安装 Localtunnel 客户端

### 设置说明
1. 确保您的系统已安装 NodeJS，您可以通过运行以下命令检查：
```bash
node -v
```
2. 通过运行以下命令全局安装 Localtunnel 客户端：
```bash
npm install -g localtunnel
```

## Pinggy

| 方法 | 隧道限制 | 速度* | 使用上限 | 匿名 | 远程节点 |
| --- | --- | --- | --- | --- | --- |
| SSH | 1 | 2MB/s 📶 | AYOR | ✅* | ✅ |

Pinggy 是一个简单的 HTTP/TCP 隧道解决方案，允许您将本地服务暴露到互联网。它通过 SSH 连接（不需要二进制文件）并为您的服务提供公共 URL。

> 默认情况下，免费计划只允许 1 个隧道。

> 注意：Pinggy 不够可靠，无法处理许多并发连接，速度也不如其他提供商。

### 先决条件

- **Pinggy 帐户（可选）** - 如果您想使用 Pinggy 的免费层，需要在 [Pinggy](https://pinggy.io/) 上创建帐户，否则您将默认使用功能有限的匿名免费层。

- **SSH 公钥（可选）** - 在一些使用较新 OpenSSH 的新版 Linux 发行版中，无认证 SSH 可能已被禁用。即使 Pinggy 不要求身份验证，Pinggy/OpenSSH 仍可能提示输入密码，导致应用程序失败。要解决此问题，只需生成一个虚拟 SSH 密钥对。

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
```

### 环境变量
```bash
PINGGY_TOKEN=your_pinggy_token_here
```
您的 Pinggy API 令牌，如果您有帐户的话。如果您没有帐户，可以留空并使用匿名免费层。
```bash
PINGGY_URL=free.pinggy.io
```
连接到 Pinggy 的 URL，默认是 `free.pinggy.io`，如果您有使用不同 URL 的 Pinggy Pro，可以更改它。
```bash
PINGGY_PREMIUM=false
```
如果您有 Pinggy Pro 帐户，设置为 `true`，这允许您创建多个隧道。
```bash
PINGGY_ARGS=""
```
Pinggy 使用标准 SSH 隧道，您可以传递附加 SSH 参数进行自定义。

### 设置说明
1. 如果您想使用具有更多功能的免费层，在 [Pinggy](https://dashboard.pinggy.io/register) 上创建 Pinggy 帐户。
2. 从您的[帐户设置](https://dashboard.pinggy.io/managetokens)获取您的 Pinggy API 令牌。
3. 使用您的 Pinggy API 令牌更新 `.env` 文件中的 `PINGGY_TOKEN` 变量。

## 自定义提供商

如果您想实现自己的提供商，请参考 `tunnels` 目录中的现有实现。`tunnels/provider.py` 文件是实现自己的提供商的模板，复制模板并相应地按照说明操作。您也可以参考现有的提供商。

您可以使用 ChatGPT 或其他 AI 工具的帮助来实现自己的提供商，ChatGPT 对话示例在这里：

https://chatgpt.com/share/6892d752-9ca8-800b-91b7-d9882794ec1c

---

## 🌍 语言版本

- **[English](Providers)** - English version
- **[中文](Providers.zh)** - 中文版本（当前页面）
