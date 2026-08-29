# Providers

This page provides an overview of the tunnel providers supported by Insta-V2Ray, including setup instructions and best practices. If there are any issues with a provider, please refer to the [Troubleshooting](Troubleshooting) page for common solutions.

### Definitions:
- **Binary exists**: The provider's binary is present either:
    - In the `./bin/` directory of the Insta-V2Ray installation
    - In the system's PATH where it's callable by name
    - In any location but the full path it's specified in the `.env` file
- **Binary executable**: The binary is executable by the user running Insta-V2Ray.
    - If the binary is not executable, you'll need to change its permissions using 
```bash
chmod +x /path/to/binary
```
- **Binary non-zero exit**: The binary returns a non-zero exit code when it attempts to start or initialize a tunnel
    - This usually indicates a configuration error, such as if authorization is not configured correctly or you do not have permission to start a tunnel (e.g. limit reached)

### Comparison Table
The table will be shown for each providers, listing the following information:

**Method**: How the tunnel is established and the requirements for it
- Static Binary: pre-built binary with all dependencies included that can be executed directly
- Repository CLI: a command-line interface that requires installation from a repository, including dependencies
- NodeJS Binary: a NodeJS-based binary that requires NodeJS to be installed
- SSH: uses OpenSSH port forwarding to create a tunnel

**Tunnel Limits**: The maximum number of tunnels that can be created simultaneously, use it at your own risk, if the tunnel provider do not explictly state the limit, it will be marked as `n/a`, however, this does not mean there is no limit, it's likely the limit is not documented or known, provider may terminate the tunnel if excessive usage is detected.

**Speed***: The maximum speed of the tunnel, with * indicates this is the measured speed on a good day, the speed may vary depending on the network conditions, and it will typically be lower
- 📶 indicates the connection may not be reliable, and not suitable for large number of concurrent connections

The speedtest is measured using V2RayN client's bulit-in speedtest and may not reflect real world usage. Testing setup.

![alt text](image-1.png)
- client PC <-> Provider <-> Insta-V2Ray server <-> V2Ray node (Note. the client PC and Insta-V2Ray server is located on the same machine)
- the WAN speed of the client PC is 1000 Mbps down and 100 Mbps up

**Usage Cap**: The maximum amount of data that can be transferred through the tunnel, if there is no cap, it will be marked as `AYOR` (At Your Own Risk), the fact some provider only provider very limited usage and speed are as slow in kbps probably means such tunneling setups aren't meant for heavy usage.

**Anonymous**: Whether the tunnel provider allows anonymous usage without an account or registration

**Remote Node**: Whether the tunnel provider supports tunneling a V2Ray node running on another server. In cases where the provider does not support remote node, you can use [SSH Tunneling](V2Ray#ssh-tunneling) to forward the port to the local V2Ray node.


## Cloudflare Tunnel

| Method | Tunnel Limits | Speed* | Usage Cap | Anonymous | Remote Node |
| --- | --- | --- | --- | --- | --- |
| Static Binary | n/a | ♾️ | AYOR | ✅ | ✅ |

Cloudflare Tunnel provide the best experience, fastest speed and most reliable connection. No accounts or domain nessecary. It's possible to create a permenant tunnel if with a custom domain, but it's not required.

> Warning: using Cloudflare Tunnel for such purpose is against Cloudflare's ToS, use at your own risk. For more information, see [Cloudflare's Terms of Service](https://www.cloudflare.com/terms/).

### Prerequisites
- **Cloudflare Binary** - exists and executable

### Environment Variables
```bash
# Cloudflare binary path or name
CLOUDFLARE_BINARY='' 
```
This can be full path or just the name if it's in PATH, default is `cloudflared`, assuming the binary is located in ./bin/

```bash
CLOUDFLARE_EXTRA_ARGS='--region=us --protocol=quic'
```
Additional arguments to pass to the Cloudflare binary for customization, full list of options can be found in the [Cloudflare documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/configure-tunnels/cloudflared-parameters/run-parameters/).

### Setup Instructions
1. Download the Cloudflare Tunnel binary from [Cloudflare's official site](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/), choose the binary for your OS and architecture.
2. Place the binary in the `./bin` directory of your Insta-V2Ray installation and rename it to `cloudflared` if necessary, otherwise, update the `CLOUDFLARE_BINARY` variable in your `.env` file to point to the correct path.

You can also use the helper script to download and install the binary automatically:
```bash
python -m helper.downloader cloudflared
```

## Zrok

| Method | Tunnel Limits | Speed* | Usage Cap | Anonymous | Remote Node |
| --- | --- | --- | --- | --- | --- |
| Static Binary | n/a | 10MB/s | 5GB/day | ❌ | ✅ |

Zrok is a solution build on OpenZiti, which can expose local services publicly to the internet, the speed is decent but not as good as Cloudflare Tunnel. Account is required.

> While the speed is fast, Zrok has a [daily limit of 5GB](https://zrok.io/pricing/), unless your V2Ray node has usage statistics, when Zrok limit is reached, the tunnel will fail silently

### Prerequisites
- **Zrok Binary** - exists and executable, login and authorization is required to setup `zrok` binary
### Environment Variables
```bash
# Zrok binary path or name
ZROK_BINARY=''
```
This can be full path or just the name if it's in PATH, default is `zrok`, assuming the binary is located in ./bin/

### Setup Instructions
Zrok already have a [quickstart guide](https://docs.zrok.io/docs/getting-started/) which document all the steps to start using Zrok.

If you already setup Zrok before, the binary stores the configuration in `~/.zrok/`

1. Register an account on [Zrok](https://myzrok.io/).
2. Download the Zrok binary from their [documentation](https://docs.zrok.io/docs/getting-started/#installing-the-zrok-command) and copy it to the required location.
3. Login to the API console at [Zrok API Console](https://api.zrok.io/) and follow the quickstart guide to acquire the token.
```bash
zrok enable your-token-here
```

You can also download the zrok binary using the helper script; however, you still need to login manually:
```bash
python -m helper.downloader zrok
```

If you're running this application outside the user's TTY or tmux session, the application/Zrok needs access to the `$HOME` environment variable and a TTY; otherwise, Zrok will fail.

## Tailscale (CLI)

| Method | Tunnel Limits | Speed* | Usage Cap | Anonymous | Remote Node |
| --- | --- | --- | --- | --- | --- |
| Repository CLI | 1* | 2MB/s📶 | AYOR | ❌ | ❌ |

> This method is not possible if Insta-V2Ray is running in a Docker container, Tailscale system binary cannot be installed in a container. If Insta-V2Ray is running in a container, you'll need to use Tailscale in Docker mode, which will create a Tailscale Docker container (not supported yet).

> When using Tailscale funnel, the domain will always be the same, e.g. `your-hostname.your-tailnet.ts.net`

[Tailscale](https://tailscale.com/) is a overlay VPN network that uses NAT traversal to connect devices behind CG-NAT. However, one of Tailscale's feature is [funnels](https://tailscale.com/kb/1223/funnel) which allows you to expose a service running on your device to the public internet, no clients needed for the recipient.

> When using Tailscale in CLI mode, only one installation of Tailscale is available per host device, hence only 1 funnel is available per host. This is not a limitation of Tailscale but the installation method. Docker mode may allow multiple funnels, but it's not supported yet.

> Note: Tailscale funnel is not reliable and slow as it uses Tailscale relay server.

### Prerequisites
- **Tailscale Binary/Installation** - Tailscale must be installed and running on the system where Insta-V2Ray is running, it also must not return non-zero exit code when starting
- **Tailscale Account** - You must have a Tailscale account and be logged in on the system where Insta-V2Ray is running

### Setup Instructions
The setup instruction only applies if you are not using Docker.
1. Create a Tailscale account on [Tailscale](https://login.tailscale.com/start).
2. Install Tailscale on your system, follow the [Tailscale installation guide](https://tailscale.com/download/linux) for your OS.
3. Start Tailscale and authenticate your account by running:
```bash
sudo tailscale up
```
  - This command will prompt you to visit a URL to authenticate your device.
4. After authentication, check Tailscale is working by running:
```bash
tailscale status
```

## LocalTunnel

| Method | Tunnel Limits | Speed* | Usage Cap | Anonymous | Remote Node |
| --- | --- | --- | --- | --- | --- |
| NodeJS Binary | n/a | 2MB/s 📶 | AYOR | ✅ | ❌ |

Localtunnel is a simple HTTP/TCP tunneling solution which uses NodeJS client to create a tunnel to a public URL. It is not as reliable or fast as other providers, but it's still possible to use. No accounts or domains are required.

> Localtunnel only works on localhost, [SSH Tunneling](V2Ray#ssh-tunneling) is required if your V2Ray node is running on a different server.

> Note: Localtunnel is not as reliable and cannot handle many concurrent connections, the speed is not as good.

### Prerequisites
- **NodeJS Runtime** - NodeJS must be installed on the system where Insta-V2Ray is running
- **Localtunnel Client** - The Localtunnel client must be installed globally on the system where Insta-V2Ray is running

### Setup Instructions
1. Ensure NodeJS is installed on your system, you can check by running:
```bash
node -v
```
2. Install the Localtunnel client globally by running:
```bash
npm install -g localtunnel
```

## Pinggy

| Method | Tunnel Limits | Speed* | Usage Cap | Anonymous | Remote Node |
| --- | --- | --- | --- | --- | --- |
| SSH | 1 | 2MB/s 📶 | AYOR | ✅* | ✅ |

Pinggy is a simple HTTP/TCP tunneling solution that allows you to expose your local services to the internet. It connects via SSH (no binary required) and provides a public URL for your service.

> By default, only 1 tunnel is allowed on free plan.

> Note: Pinggy is not as reliable and cannot handle many concurrent connections, the speed is not as good.

### Prerequisites

- **Pinggy Account (optional)** - If you want to use Pinggy's free tier, you need to create an account on [Pinggy](https://pinggy.io/), otherwise you'll be defaulted to the anonymous free tier which has limited features.

- **SSH Public Key (optional)** - On some newer Linux distributions with newer OpenSSH, no-auth SSH is disabled. Even if Pinggy requires no authentication, Pinggy/OpenSSH may still prompt for a password, causing the application to fail. To fix this, simply generate a dummy SSH keypair.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
```

### Environment Variables
```bash
PINGGY_TOKEN=your_pinggy_token_here
```
Your Pinggy API token, if you have an account. If you don't have an account, you can leave this empty and use the anonymous free tier.
```bash
PINGGY_URL=free.pinggy.io
```
URL to connect to Pinggy, default is `free.pinggy.io`, you can change it in case you have Pinggy Pro with different URL.
```bash
PINGGY_PREMIUM=false
```
Set to `true` if you have a Pinggy Pro account, which allows you to create multiple tunnels.
```bash
PINGGY_ARGS=""
```
Pinggy uses standard SSH tunneling, you can pass additional SSH arguments for customization.

### Setup Instructions
1. Create a Pinggy account on [Pinggy](https://dashboard.pinggy.io/register) if you want to use the free tier with more features.
2. Get your Pinggy API token from your [account settings](https://dashboard.pinggy.io/managetokens).
3. Update the `PINGGY_TOKEN` variable in your `.env` file with your Pinggy API token.

## Custom Providers

If you would like to implement your own provider, please refer to the `tunnels` directory for existing implementations. The file in `tunnels/provider.py` is a template for implementing your own provider, copy the template and follow the instructions accordingly. You can also refer to the existing providers.

You can use the help of ChatGPT or other AI tools to help you implement your own provider, example of ChatGPT conversation here.

https://chatgpt.com/share/6892d752-9ca8-800b-91b7-d9882794ec1c
