# 公共访问

本文档提供了为 Insta-V2Ray 设置公共访问的快速入门指南。它假设您有一个设置了 Insta-V2Ray 的服务器，并且您处于 CG-NAT 环境中，无法在端口 443 上设置正常的反向代理。

## 推荐设置

永久 Cloudflare Tunnel + Cloudflare Pages 代理

### 设置域名

您可以使用免费域名，如 `dpdns.org`，它可以由 Cloudflare 管理并用于 Cloudflare 永久隧道。

您可以按照这个网站 [DigitalPlat](https://domain.digitalplat.org/) 以及 YouTube 视频进行注册并使用 Cloudflare 管理。

<iframe width="560" height="315" src="https://www.youtube.com/embed/7kfsTsTKYBs?si=-oyyAF3uY98YsJv4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<iframe width="560" height="315" src="https://www.youtube.com/embed/K_cqWsHQaGI?si=yiqdrs6BEZaQ-gB0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### 设置 Cloudflare Tunnel

要设置 Cloudflare Tunnel，您需要设置 Cloudflare Zero Trust。

设置完成后，转到 `Zero Trust` -> `Networks` -> `Tunnels` 并创建新隧道。有关详细说明，请参阅 [Cloudflare Tunnel 文档](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/)。

推荐的隧道设置是使用在 Docker 容器中运行的 `cloudflared`。

隧道设置完成后，选择隧道并点击 `Edit`。
- 进入 `public hostname` 并添加新的公共主机名
- 子域可以是您喜欢的任何名称，域是您之前注册的相同 `dpdns.org` 域
- 对于 `Service`，选择 `HTTP` 并输入您的 Insta-V2Ray 服务器的 URL，通常是 `http://insta-v2ray-server-ip:5000`

设置完成后，您应该能够在 `https://yoursubdomain.your.dpdns.org` 公开访问控制面板。

### 设置 Cloudflare Pages 代理

免费域名 `dpdns.org` 可能会被您打算使用 Insta-V2Ray 的某些网络进行 SNI 投毒，您可以使用 Cloudflare Pages 代理来绕过这个问题，它提供 `pages.dev` 或 `workders.dev` 域名，对 SNI 投毒的意义较小。虽然 Cloudflare Pages 可能不是 V2Ray 节点的好选择，但它仍然适合基本的 HTTP 代理，如 Insta-V2Ray 控制面板。

要设置 Cloudflare Pages 代理，请按照以下步骤操作：
1. 转到 [Cloudflare Pages](https://pages.cloudflare.com/) 并创建新项目。
2. 创建新页面并选择 `Workers`，然后选择 `Start with Hello World`。
3. 给它一个名称或使用默认名称，然后编辑代码（将 `url.hostname` 替换为您刚刚为 Cloudflare Tunnel 提供的 `dpdns.org` 域）
```javascript
export default {
  async fetch(request, env) {
    let url = new URL(request.url);
    url.hostname = 'api.openai.com'
    return fetch(new Request(url, request));
  },
};
```
4. 点击 `Save and Deploy` 部署页面。

---

## 🌍 语言版本

- **[English](Public.md)** - English version
- **[中文](Public.zh.md)** - 中文版本（当前页面）
