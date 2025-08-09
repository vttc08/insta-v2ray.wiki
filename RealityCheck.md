# Reality Check

This project is great and all, but here I have to inject a dose of reality  with cold water (泼冷水).

## Real Domain, Real Domain, Real Domain

If you are using a real domain, you will have to deal with the reality of the internet, which is that a domain can be blocked by malicious networks. Especially for domains used for tunneling. Tunnel providers only provide a few domain at their disposal. If you use tunneling providers, you are at the mercy of the their servers and must use a their real domain, they won't let you spoof your SNI (easily possible with your own servers). If that domain is blocked, you are done. And there are only so many tunnel providers.

With wildcards such as `*.trycloudflare.com`, that's all the authoritarian regime have to do to cripple the entire Cloudflare Tunnel network. One. Single. Line. 19. Characters. 

**And yes, just few lines of wildcard will render this project of 3500 lines of code COMPLETELY USELESS.**

## The Freeloading Spirit

The project is designed for those with no budgets who want to 白嫖 (freeload). Buying a VPS is a solution for remote access services behind CG-NAT, the same VPS makes a great V2Ray server. However, it costs money, and I understand that not everyone can afford it. Which is why this project uses completely free tunnel providers, to provide a way for those who cannot afford a VPS but still access their home network remotely, in the [post-apocalyptic Tailscale world](https://github.com/tailscale/tailscale/issues/13839).

Using free providers is a double-edged sword, you get what you pay for. They are slow, unreliable and can shut down at any time. In fact, one of the provider which I did not implement because their website died while creating this project; and another because it's too slow, straight up unusable. Unless you use Cloudflare Tunnel (maybe Zrok), the only fast and reliable provider, but at this point, wouldn't my project just be a bloated cloudflared wrapper? And if `*.trycloudflared.com` is used, the cloudflared wrapper is now a garbage wrapper.

So what does a VPS provide? Stable, reliable, fast remote access to both your home network and the hostile network. With a real server, you'll not limited to the WS/gRPC+TLS protocol with a real SNI, something that works behind a CDN or free tunnel providers. Instead, you can use Reality, Hysteria, any fake SNI too, easily. Just standard TLS, choose a fake domain, self-signed certificate, and you're good to go. And the domain can be anything, because you own the server. 

Speaking of free-loading, you can freeload a VPS, such as [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/), when setup correctly, you can get up to 4 cores, 24GB RAM, 200GB SSD, 10TB monthly traffic for free, forever. While depending on your region, it may not be the best, or even lacking compared to Cloudflare Tunnel, but it's still a VPS, fake domain, any protocols, even if `trycloudflare.com` is blocked, you can just spoof `tryoracle.com` on your VPS. As for free-loading Oracle Cloud vs other free tunnel providers, Oracle Cloud can provide 5-10MB/s+ on a bad day, consistently, unblockable, while free tunnel providers go in kbps range and constant timeouts. Even with 100 ms latency and slower speed (than Cloudflare Tunnel), it's still clear freeloading Oracle Cloud is way better than free providers that barely works.

While I mentioned chain proxying in the [Troubleshooting](Troubleshooting.md) page, we can also freeload public V2Ray node (I won't link to any) and chain it with a permanent Cloudflare Tunnel or any Insta-V2Ray providers, I wouldn't be surprised if the experience on a free V2Ray node is better than a free tunnel provider.

And if you want blazing fast VPS for cheap, [Vultr](https://www.vultr.com/?ref=9751750-9J) offers pay as you go, on demand VPS, as low as $0.01/hour, that you can use only if you encounter hostile networks and shut down after. Or opt for [RackNerd](https://my.racknerd.com/aff.php?aff=15315), the yearly plan is as low as $12/year.

## What does it go from now?
Did I just waste a month of my life creating this project? Not really. I learned quite a bit about V2Ray, Python, Flask and Frontend work, as well as tunnel providers and documentation. Free tunnel providers gives pain, but still a good way to gain insights on tunneling. So what would I do from now? I will continue to maintain this project, maybe add more providers, refactor the code and documentation.

As for V2Ray, I think proxy chaining or CDN may be the next step forward. Instead of using slow tunnel providers, we can use Cloudflare permanent tunnel, even with a dirty domain, just to make it publicly accessible, then chain it with a public V2Ray node or a CDN, which have the responsibility of getting around the hostile network. This way, we can have a fast, reliable, and unblockable V2Ray node that can also access local resources.