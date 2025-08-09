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

```bash
SUBSCRIPTION_PASSWORD=your_secure_subscription_password_here
```
Password for accessing V2Ray subscription URLs. Must be at least 16 characters long and contain uppercase letters and digits. If less than 16 characters, it will be randomly generated using SHA-256. e.g. `http://localhost:5000/$SUBSCRIPTION_PASSWORD/subscription` which will be used by clients

```bash
TUNNEL_URLS=vless://,vmess://
```
Comma-separated list of V2Ray URLs. Each URL should be a valid VLESS or VMess URL according that meet [node requirements](V2Ray.md#inbound-requirements).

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

After configuring the basic settings, you can add provider-specific configurations. Please refer to [providers documentation]() for details on how to configure each tunnel provider.

### Logging Configuration

By default, the app will log to the console as well as to `app.log` in the project root. 
```bash
# Log level
LOG_LEVEL=INFO

# Log file path
LOG_FILE=app.log
```

When done configuring, check out [V2Ray Setup](V2Ray.md) for setting up your V2Ray node, or [Tunnel Providers](Providers.md) for configuring tunnel providers.