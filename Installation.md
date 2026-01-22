# Installation Guide

This guide covers installing Insta-V2Ray on various platforms.

## System Requirements

- **Python Runtime** (Python 3.10+ recommended)
- **Operating System:** Linux, macOS, Docker (to be supported later)
- **Network:** Internet connection for tunnel providers, this wiki assumes the V2Ray home server is not behind a hostile network
- **V2Ray Node:** A local V2Ray server running (see [V2Ray Configuration](V2Ray) if needed)

## Installation Methods

### Method 1: Bare Metal/VM/LXC/WSL

Windows installation is not tested yet, for Windows users, WSL works well. Python runtime is required.

#### 1. Clone the Repository

```bash
git clone https://github.com/vttc08/insta-v2ray.git
cd insta-v2ray
```

#### 2. Install Python Dependencies

```bash
# Using pip
pip install -r requirements.txt
```

#### 3. Set Up Configuration

```bash
# Copy the example environment file
cp .env.example .env
```

Continue to [configuration] to setup the `.env` file,

#### 4. Install Tunnel Provider Binaries (optional)

[Tunnel providers](Providers) 

If you want to use specific tunnel providers, you may need to install binaries manually. Without these, the application will only use providers that use simple SSH tunnels.

By default the application will search for binaries in the `bin/` directory, which is also configurable in the `.env` file.

#### 5. Configure V2Ray Node

If you haven't set up a V2Ray node yet, follow the [V2Ray Configuration](V2Ray) guide to create your local V2Ray server.

Alternatively, there is a provided `xray.json` with hardcoded configuration and a corresponding URL in the `.env.example` file.

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
cp .env.example .env
xray -c xray.json &
```

#### 6. Run the Application
```bash
gunicorn --bind 0.0.0.0:5000 main:app
```

The application will start the production server on port 5000 by default. Assuming you did not change the API Password in the environment file, you can access the web dashboard at:

[http://localhost:5000/your_secure_api_password_here/dashboard](http://localhost:5000/your_secure_api_password_here/dashboard)

### Method 2: Docker (Coming Soon)

Docker support is planned for future releases.


Once you are done with the installation, you can proceed to the [Configuration Guide](Configuration) to set up your environment variables and configuration files.