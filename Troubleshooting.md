# Troubleshooting

This page contains common issues regarding Insta-V2Ray node -1 issue or tunnel provider issues, and their solutions.

## Common Issues

In some cases, you may encounter issues which prevents V2Ray node from working properly in your client. 

[Error Toast Message](#error-toast-message) - issues with starting tunnel

[Tunnel Shows -1 but is started in dashboard](#tunnel-shows--1-but-is-started-in-dashboard) - issues with tunnel provider or current network

[My subscription URL is not working](#my-subscription-url-is-not-working) - issues with subscription

[I can't access anything using V2Ray](#i-cant-access-anything-using-v2ray) - issues with accessing websites

### Error Toast Message
If you use the frontend, you may see an error toast message like, `Unable to start tunnel`. In this case, the V2Ray URL will not be added to subscription and it will not be visible to the V2Ray client, the dashboard will show the tunnel as `stopped`.

- **Tunnel Provider Runtime Error** - the error on the frontend occurs because the backend is unable to start the tunnel provider, either via provided binary or SSH. This can be caused by various issues, such as missing binary, configuration error or if the binary exited with non-zero status code.
    - To resolve the issue, please check the backend server logs and also follow the [provider documentation](Providers) to ensure the provider is configured correctly.

- **No Public URL Found in Time** - the error on the frontend occurs because the backend is unable to get a public URL from the tunnel provider that matches the expected URL of the provider without the timeout threshold of 10 seconds. If no Runtime error like above is found, this is likely caused by the provider not being able to start the tunnel in time.
    - The tunnel provider's network may be busy or the provider may be having issues, for [Zrok](Providers#zrok), it may take more than 10 seconds to start a tunnel, in this case, you can try to manually start the tunnel again.
    - The tunnel provider is not configured correctly, hence it's not outputting the expected URL, please refer to the [provider documentation](Providers) to ensure the provider is configured correctly.

### Tunnel Shows -1 but is started in dashboard
If you see a tunnel in the dashboard that shows `-1` in V2Ray client but in the dashboard shows the tunnel is started and has a public URL, this is likely caused by the following issues:
- **SSH Forwarding not setup** - if the tunnel provider does not support remote node, it will default to using the port of the V2Ray node and defaulting to `localhost`, such tunnel providers will not work unless you have [SSH forwarding](V2Ray#ssh-tunneling) setup.
- **Provider Issues** - the tunnel provider or the binary is having problems, e.g. in some cases for Tailscale funnel, even if the funnel is started and a public URL is generated, Tailscale does not tunnel the traffic correctly, leading to errors even in web browser. You can try manually restarting the tunnel or ignore the provider.
- **Provider Expired** - some providers will automatically expire the tunnel after a certain period of time, in this case, you must manually restart the tunnel and refresh the subscription. You can also set a keep-alive interval in the `.env` file to automatically restart the tunnel before it expires, see [Provider Expire/Keep-Alive](Configuration#provider-expirekeep-alive) for details.
- **Malicious Network** - if you are behind a hostile network, the network provider may be SNI poisoning some provider URLs, by hijacking certificates or resetting the connection, sadly this is a [reality check](RealityCheck) and one of the downfall of using this project

How to distinguish the errors:

If a V2Ray node shows `-1` in the V2Ray client, but the dashboard shows the tunnel is started and has a public URL, you can try to access the public URL in a web browser. If the web browser returns `NET_ERR_CERT_AUTHORITY_INVALID` error or an error code `ERR_CONNECTION_RESET` (both shown below), then your network is malicious and hijacking the connection, the provider is not usable without further configuration. If other errors such as `ERR_CONNECTION_REFUSED`, `CLOSED`, `ABORTED`, and no certificate error, then the provider is likely having issues.

![alt text](6f7818db1fec4cdc4a48e303c3b30d3fc64ed15b.png)

![alt text](image-4.png)

In the cases of V2Ray nodes, especially WebSocket nodes with a path, if you go to the public URL in a web browser, the expected result is a 404 error, and going to `/path` should return `Bad Request`.

### My subscription URL is not working
Different clients have different ways of importing subscription URLs, Insta-V2Ray provide a simple plaintext on a page for clients, it's tested to work with V2RayN, V2RayNG, and NekoBox. As long as your client can fetch text from a URL, it should work.

Here are some potential issues that cause the subscription URL not working:
- **General Failure from V2RayNG Android** - this is expected, because the subscription URL's content is empty as there are no V2Ray nodes configured yet, you must start some tunnels first then the subscription URL will be populated with V2Ray nodes.
- **Insta-V2Ray server is not reachable** - the Insta-V2Ray server is not accessible in your network. 
    - If you're using a local URL, e.g. 192.168.0.123, you will not be able to access it from a public network. 
    - If your Insta-V2Ray is running on HTTP, this makes it easy for censors to intercept the traffic and replace it with a blocked page, so make sure you are using HTTPS. 
    - Make sure you entered the correct subscription URL (configured in the `.env` file), follow the [configuration](Configuration) guide to get the correct URL.
    - Check the Insta-V2Ray server URL on a web browser first, if it shows error, then subscription will not work; if not, then the issue is likely with your V2Ray client.
    - For issues #1,3,4 or if you encoutered `NET::ERR_CERT_AUTHORITY_INVALID` error, please follow [public access setup](Public) and specifically [Cloudflare Pages Proxy](Public#cloudflare-pages-proxy) to resolve issues and get a clean URL.
- **Wrong URL/Password** - if you provided a subscription password in the `.env` file but tries to access the URL with the correct but results in a 404 error, then the password is not strong enough, and the Insta-V2Ray server has generated a new password, you can either update the `.env` file with a [password meeting the requirements](Configuration#required-settings) or check the current logs to see the generated password

### I can't access anything using V2Ray
If you can connect to the V2Ray node but cannot access any websites, several issues may be causing this:
- **3X-UI is blocking private addresses** - if you can access other website but not local addresses, you may need to disable the LAN blocking in 3X-UI, see [V2Ray Setup](V2Ray#access-local-resources) for details. For other V2Ray GUI, please refer to their documentation.
- **V2Ray Node is not configured correctly** - ensure the UUID, port, transport path is setup correctly in both V2Ray server and Insta-V2Ray `.env` file, the app will not check the validity of the V2Ray node, even dummy nodes will be accepted and tunneled
- **Can't access anything** - If both local resources and the internet are inaccessible, you might be using another VPN or proxy to reach Insta-V2Ray and get the subscription URL. Testing nodes while connected to a 3rd party VPN means the results reflect that VPN's environment, not yours. On mobile devices, only one VPN can be active at a time—connecting to Insta-V2Ray will disconnect the other VPN, even if the Insta-V2Ray node doesn't work.
    - Disconnect the 3rd party VPN or proxy, then test the V2Ray node again, if none of the nodes work without the 3rd party VPN but work with it, then proceed next 

Chain/Dialer Proxy

If your 3rd-party VPN or proxy supports V2Ray, you can use the Chain/Dialer Proxy feature (tested in NekoBox). This lets you connect to a 3rd-party node first, then route traffic through your Insta-V2Ray node. Use this if Insta-V2Ray nodes don't work directly but do work when chained through a 3rd-party node. The 3rd-party node helps bypass network blocks, while Insta-V2Ray gives access to your local resources.
