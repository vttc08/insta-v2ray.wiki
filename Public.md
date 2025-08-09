# Public Access

This document provides a quick start guide for setting up Insta-V2Ray with public access. It assumes you have a server with Insta-V2Ray setup and you have a CG-NAT environment where setting up a normal reverse proxy on port 443 is not possible.

## Recommended Setup

Permanent Cloudflare Tunnel + Cloudflare Pages Proxy

### Setup Domain Name

You can use free domain names such as `dpdns.org` which can be managed by Cloudflare and used for Cloudflare permanent tunnel.

You can follow the this webshite, [DigitalPlat](https://domain.digitalplat.org/), as well as YouTube videos on registration and managing it with Cloudflare.

<iframe width="560" height="315" src="https://www.youtube.com/embed/7kfsTsTKYBs?si=-oyyAF3uY98YsJv4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<iframe width="560" height="315" src="https://www.youtube.com/embed/K_cqWsHQaGI?si=yiqdrs6BEZaQ-gB0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Setup Cloudflare Tunnel

To setup a Cloudflare Tunnel, you'll need to setup Cloudflare Zero Trust.

Once setup, go to `Zero Trust` -> `Networks` -> `Tunnels` and create a new tunnel. Refer to the [Cloudflare Tunnel documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/) for detailed instructions.

The recommended tunnel setup is using `cloudflared` running in a Docker container.

After the tunnel is setup, select the tunnel and click `Edit`. 
- proceed to `public hostname` and add a new public hostname
- subdomain can be anything you like, and domain is the same `dpdns.org` domain you registered earlier
- for `Service`, select `HTTP` and enter the URL of your Insta-V2Ray server, which is usually `http://insta-v2ray-server-ip:5000`

After setup, you should be publicly access the dashboard at `https://yoursubdomain.your.dpdns.org`.

### Setup Cloudflare Pages Proxy

The free domain name `dpdns.org` may be SNI poisoned by some networks you intend to use Insta-V2Ray, and you can use Cloudflare Pages Proxy to bypass this issue, which provide a `pages.dev` or `workders.dev` domain that makes less sense for SNI poisoning. Although Cloudflare Pages may not be a good choice for V2Ray node, it's still good for basic HTTP proxying such as the Insta-V2Ray dashboard.

To setup Cloudflare Pages Proxy, follow these steps:
1. Go to [Cloudflare Pages](https://pages.cloudflare.com/) and create a new project.
2. Create a new page and select `Workers` then `Start with Hello World`.
3. Give it a name or use the default name, then edit the code (replace `url.hostname` with the `dpdns.org` domain you just provided for Cloudflare Tunnel)
```javascript
export default {
  async fetch(request, env) {
    let url = new URL(request.url);
    url.hostname = 'api.openai.com'
    return fetch(new Request(url, request));
  },
};
```
4. Click `Save and Deploy` to deploy the page.



