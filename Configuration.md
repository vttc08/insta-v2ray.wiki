# Configuration Guide

This guide covers how to configure Insta-V2Ray using environment variables and configuration files.

## Environment Variables Overview

Insta-V2Ray uses environment variables for configuration. Create a `.env` file in the project root directory.

## Basic Configuration

The example configuration file `.env.example` contains all the required and optional settings. Copy it to `.env` and edit as needed.
### Required Settings

```bash
API_PASSWORD=your_secure_api_password_here
```
Password for accessing the API by frontends, e.g. `http://localhost:5000/$API_PASSWORD/...`

Additionally, this is the password used to access the web dashboard.

```bash
SUBSCRIPTION_PASSWORD=your_secure_subscription_password_here
```
Password for accessing V2Ray subscription URLs. Must be at least 16 characters long and contain uppercase letters and digits. If less than 16 characters, it will be randomly generated using SHA-256. e.g. `http://localhost:5000/$SUBSCRIPTION_PASSWORD/subscription` which will be used by clients

```bash
TUNNEL_URLS=vless://,vmess://
```
Comma-separated list of V2Ray URLs. Each URL should be a valid VLESS or VMess URL according that meet [node requirements](V2Ray#inbound-requirements).

```bash
FLASK_SECRET_KEY=your_random_secret_key_here
```
Used for session encryption and CSRF protection. Generate a random key using Python:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Optional Settings

```bash
# Development/Production Mode
MODE=production  # or development, dev, debug, test

# Binary Path (default: ./bin relative to project root)
BIN_PATH=./bin

# Logging Level
LOG_LEVEL=INFO  # DEBUG, INFO, WARNING, ERROR, CRITICAL
```
### Provider-Specific Settings

After configuring the basic settings, you can add provider-specific configurations. Please refer to [providers documentation](Providers) for details on how to configure each tunnel provider.

#### Provider Expire/Keep-Alive

The application supports setting expiry and keep-alive intervals for tunnel providers. By default, providers expire after 8 hours (28800 seconds) and have no keep-alive.

- Expire: the number of seconds the tunnel will remain active before being terminated automatically
- Keep-Alive: the number of seconds the app will restart the tunnel to remain active, useful if providers restrict session duration

Use the following format in the `.env` file:
```bash
PROVIDERCLASS_KEEPALIVE=3600  # e.g. 1 hour
PROVIDERCLASS_EXPIRE=28800     # e.g. 8 hours
```
Replace `PROVIDERCLASS` with the actual class name of the provider as defined in the codebase (for manually created providers). Currently, these provider classes are present: `Pinggy`, `Cloudflare`, `Tailscale`, `LocalTunnel`, `Zrok`.

If no value are set, the defaults will be used. If the value is set to `0`, the feature is disabled. In the case above, the app will restart the tunnel every hour and shut it down after 8 hours.

> Warning: While the keep-alive can help maintain active tunnels and bypass provider restrictions, some providers may ban users for keep-alive usage. Use with caution. Using tunnel without expiry will lead to heavy resource consumption.

### Logging Configuration

By default, the app will log to the console as well as to `app.log` in the project root. 
```bash
# Log level
LOG_LEVEL=INFO

# Log file path
LOG_FILE=app.log
```

When done configuring, check out [V2Ray Setup](V2Ray) for setting up your V2Ray node, or [Tunnel Providers](Providers) for configuring tunnel providers.

### Custom Frontend Configuration

By default, Insta-V2Ray will serve a Cloudflare unauthorized page when accessing the root URL. 

![alt text](image-8.png)

To customize the frontend, you can create your own HTML files and place them in the `templates/` directory and set the `CUSTOM_FRONTEND` variable in the `.env` file to `true`. Replace the `templates/index.html` with your own single page HTML file.

```bash
CUSTOM_FRONTEND=true
```

> Note: Linking local CSS stylesheets and JavaScript files is not supported, you'll need to contain the resources within the HTML.
