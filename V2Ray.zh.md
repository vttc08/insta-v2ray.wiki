# V2Ray 设置

## 节点创建

要创建本地 V2Ray 节点，推荐使用 3X-UI 图形界面，或者您也可以使用 `xray` 二进制文件和配置文件。这在[安装指南](Installation.zh)中有记录。

3X-UI 的安装和配置可以在 [3X-UI 文档](https://github.com/MHSanaei/3x-ui/wiki)中找到。

### 入站要求
![入站要求](image.png)
- **协议：** 必须是 VLESS 或 VMESS
- **端口：** 任何未使用的端口
- **备注：** 可选，但建议为节点设置名称
- **IP 地址：** 必须是私有 IPv4 地址（例如，`192.168.x.x`、`10.x.x.x`、`172.16.x.x`），不支持主机名或 WAN IP
- **传输：** 仅支持 WebSocket 或 gRPC

使用 3X-UI 时，复制节点 URL 时，IP 地址将自动替换为用于访问 UI 的 IP 地址，除非在 `Listen IP` 中另有指定。要修复此问题，您可以在 Windows 上使用 [V2RayN 客户端](https://github.com/2dust/v2rayN)：
- 右键单击并选择 `Edit configuration`
- 将 `address` 更改为 V2Ray 节点的本地 IP 地址
- 按 `Ctrl-C` 复制配置，这将是正确的配置

### 访问本地资源

Insta-V2Ray 的目的是访问 NAT 后面的本地资源，因此 V2Ray 节点应配置为访问私有 IP 地址。在 3X-UI 中需要额外设置。

`Xray Configs` > `Basic Routing` > `Blocked IPs` 并取消勾选 `Private IPs`

![3x-ui-1](image-6.png)

![3x-ui-2](image-7.png)

### SSH 隧道

某些隧道提供商不支持在另一台服务器上运行的隧道服务，只能配置端口，主机假设为 `localhost`，如果您的 V2Ray 节点与 Insta-V2Ray 在同一台服务器上运行，这不是问题，如果不是，您可以使用 SSH 隧道将端口转发到本地 V2Ray 节点。

SSH 隧道命令示例，假设您的 V2Ray 节点在 `192.168.1.100:10000` 上运行：

```bash
ssh -N -L 0.0.0.0:10000:192.168.1.100:10000 -i optional-key-file user@192.168.1.100
```
- 此命令将把端口 `10000` 从远程 V2Ray 服务器转发到运行 Insta-V2Ray 的本地机器，这等同于 V2Ray 节点在 `localhost:10000` 上运行

---

## 🌍 语言版本

- **[English](V2Ray)** - English version
- **[中文](V2Ray.zh)** - 中文版本（当前页面）
