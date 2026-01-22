# V2Ray Setup

## Node Creation

To create a local V2Ray node, 3X-UI is recommended GUI, alternatively, you can use `xray` binary and configuration files. This is documented in the [Installation Guide](Installation).

The installation and configuration of 3X-UI can be found in the [3X-UI documentation](https://github.com/MHSanaei/3x-ui/wiki).

### Inbound Requirements
![inbound requirement](image.png)
- **Protocol:** must be VLESS or VMESS
- **Port:** any unused ports
- **Remarks:** optional, but recommended to set a name for the node
- **IP Address:** Must be a private IPv4 address (e.g., `192.168.x.x`, `10.x.x.x`, `172.16.x.x`), hostnames or WAN IPs are not supported
- **Transmission:** only WebSocket or gRPC are supported

When using 3X-UI, when you copy the node URL, the IP address will be automatically replaced the IP address that is used to access the UI, unless specified otherwise with `Listen IP`. To fix it, you can use the [V2RayN client](https://github.com/2dust/v2rayN) on Windows. 
- right click and `Edit configuration`
- change `address` to the local IP address of the V2Ray node
- press `Ctrl-C` to copy the configuration, this will be the correct configuration

### Access Local Resources

The intent of Insta-V2Ray is to access local resources behind NAT, so the V2Ray node should be configured to access private IP address. Additional setup is needed in 3X-UI.

`Xray Configs` > `Basic Routing` > `Blocked IPs` and uncheck `Private IPs`

![3x-ui-1](image-6.png)

![3x-ui-2](image-7.png)

### SSH Tunneling

Certain tunnel providers do not support tunneling services running on another server, only port is configurable, the host is assumed to be `localhost`, if your V2Ray node is running on the same server as Insta-V2Ray, this is not an issue, if not, you can use SSH tunneling to forward the port to the local V2Ray node.

Example SSH tunnel command, assuming your V2Ray node is running on `192.168.1.100:10000`:

```bash
ssh -N -L 0.0.0.0:10000:192.168.1.100:10000 -i optional-key-file user@192.168.1.100
```
- this command will forward port `10000` from the remote V2Ray server to the local machine where Insta-V2Ray is running, this is equivalent to V2Ray node running on `localhost:10000`