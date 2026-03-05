# Cloudflare Tunnel Setup Guide (Linux & Windows)

This document explains how to install and configure **Cloudflare Tunnel (cloudflared)** to expose local services (API, Media, Webhook, Dashboard, etc.) through a public domain.

Example architecture:

```
api.yogawithdoctor.com        → localhost:5000
media.yogawithdoctor.com      → localhost:5002
notification.yogawithdoctor.com → localhost:5005
payment.yogawithdoctor.com    → localhost:5006
community.yogawithdoctor.com  → localhost:5007
admin.yogawithdoctor.com      → localhost:5173
```

---

# Step 1 — Install Cloudflare Tunnel (cloudflared)

## Linux (Ubuntu / Pop!_OS)

Add Cloudflare repository:

```bash
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloudflare-main.gpg
```

```bash
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared jammy main" | sudo tee /etc/apt/sources.list.d/cloudflared.list
```

Update packages:

```bash
sudo apt update
```

Install cloudflared:

```bash
sudo apt install cloudflared
```

Verify installation:

```bash
cloudflared --version
```

---

## Windows

Download the binary from:

```
https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/installation/
```

Or install via winget:

```powershell
winget install --id Cloudflare.cloudflared
```

Verify installation:

```powershell
cloudflared --version
```

---

# Step 2 — Login to Cloudflare

Login to authorize your Cloudflare account.

## Linux

```bash
cloudflared tunnel login
```

## Windows

```powershell
cloudflared tunnel login
```

A browser window will open.

Select your domain and click **Authorize**.

After successful login you should see:

```
You have successfully logged in.
Credentials saved to:
~/.cloudflared/cert.pem
```

Windows path example:

```
C:\Users\username\.cloudflared\cert.pem
```

---

# Step 3 — Create Tunnel

Create a new tunnel.

## Linux

```bash
cloudflared tunnel create ywd-dev
```

## Windows

```powershell
cloudflared tunnel create ywd-dev
```

Example output:

```
Tunnel credentials written to:

~/.cloudflared/<TUNNEL-ID>.json
```

Save this **JSON credentials file path**.

---

# Step 4 — Add DNS Routes

Each subdomain must be mapped to the tunnel.

Example commands:

## Linux

```bash
cloudflared tunnel route dns ywd-dev api.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev media.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev notification.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev payment.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev community.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev admin.yogawithdoctor.com
```

## Windows

Same commands:

```powershell
cloudflared tunnel route dns ywd-dev api.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev media.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev notification.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev payment.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev community.yogawithdoctor.com
cloudflared tunnel route dns ywd-dev admin.yogawithdoctor.com
```

Cloudflare will automatically create **CNAME records**.

---

# Step 5 — Create Tunnel Config File

Create config file:

## Linux

```bash
nano ~/.cloudflared/config.yml
```

## Windows

Create file:

```
C:\Users\username\.cloudflared\config.yml
```

Example configuration:

```yaml
tunnel: ywd-dev
credentials-file: /home/username/.cloudflared/<TUNNEL-ID>.json

ingress:
  - hostname: api.yogawithdoctor.com
    service: http://localhost:5000

  - hostname: media.yogawithdoctor.com
    service: http://localhost:5002

  - hostname: notification.yogawithdoctor.com
    service: http://localhost:5005

  - hostname: payment.yogawithdoctor.com
    service: http://localhost:5006

  - hostname: community.yogawithdoctor.com
    service: http://localhost:5007

  - hostname: admin.yogawithdoctor.com
    service: http://localhost:5173

  - service: http_status:404
```

Replace `<TUNNEL-ID>.json` with your actual credentials file.

Windows example path:

```
C:\Users\username\.cloudflared\<TUNNEL-ID>.json
```

---

# Step 6 — Run Tunnel

## Linux

```bash
cloudflared tunnel run ywd-dev
```

## Windows

```powershell
cloudflared tunnel run ywd-dev
```

Test in browser:

```
https://api.yogawithdoctor.com
```

---

# Step 7 — Run Tunnel as System Service

Optional but recommended for persistent tunnels.

## Linux

Install service:

```bash
sudo cloudflared service install
```

Start service:

```bash
sudo systemctl start cloudflared
```

Check status:

```bash
systemctl status cloudflared
```

---

## Windows

Install service:

```powershell
cloudflared service install
```

Start service:

```powershell
net start cloudflared
```

---

# Useful Commands

List tunnels:

```bash
cloudflared tunnel list
```

Show tunnel info:

```bash
cloudflared tunnel info ywd-dev
```

Delete DNS route:

```bash
cloudflared tunnel route dns delete api.yogawithdoctor.com
```

Stop tunnel:

```
CTRL + C
```

---

# Example Architecture

```
Internet
   │
Cloudflare
   │
Cloudflare Tunnel
   │
Local Machine
   ├── 5000 → Core API
   ├── 5002 → Media Service
   ├── 5005 → Notification Service
   ├── 5006 → Payment Service
   ├── 5007 → Community Service
   └── 5173 → Admin Dashboard
```

---

# Benefits

• No open ports required
• Secure HTTPS automatically
• Stable webhook URLs
• No need for ngrok
• Works with Mux, Expo, APIs, and microservices

---

# Recommended Subdomain Structure

```
api.yogawithdoctor.com
media.yogawithdoctor.com
notification.yogawithdoctor.com
payment.yogawithdoctor.com
community.yogawithdoctor.com
admin.yogawithdoctor.com
```

---

# End of Document

---

## Created by

[![Md Sakib Hasan](https://github.com/thesakibdev.png?size=120)](https://github.com/thesakibdev)

**Md Sakib Hasan**  
https://github.com/thesakibdev
