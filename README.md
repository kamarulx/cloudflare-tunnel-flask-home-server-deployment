# cloudflare-tunnel-flask-home-server-deployment
Cloudflare Tunnel + Flask Home Server Deployment

Deploy a Flask web application securely from a home server using Cloudflare Tunnel, Supervisor, and Ubuntu Server — without port forwarding or exposing your public IP.

---

# Features

* Secure public access via Cloudflare Tunnel
* No port forwarding required
* HTTPS automatically handled by Cloudflare
* Supervisor-managed Flask application
* systemd-managed cloudflared service
* Works behind CGNAT
* Home server friendly

---

# Architecture

Internet - Cloudflare - Cloudflare Tunnel - Ubuntu Home Server - Flask Application

---

# Requirements

* Ubuntu Server
* Python 3
* Flask
* Supervisor
* Cloudflare account
* Domain name

---

# Install cloudflared

Download:

```bash id="yjcvz9"
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o cloudflared

chmod +x cloudflared

sudo mv cloudflared /usr/local/bin/
```

Verify:

```bash id="twml4n"
cloudflared --version
```

---

# Authenticate Cloudflare

Login:

```bash id="p5a8n2"
cloudflared tunnel login
```

Authorize the domain in browser.

---

# Create Tunnel

```bash id="3ln3zv"
cloudflared tunnel create dashboard-tunnel
```

This generates:

* Tunnel UUID
* Credentials JSON

---

# Tunnel Configuration

Create:

```bash id="mt25tv"
nano ~/.cloudflared/config.yml
```

Example:

```yaml id="zxgv42"
tunnel: YOUR-TUNNEL-ID

credentials-file: /home/USER/.cloudflared/YOUR-TUNNEL-ID.json

ingress:
  - hostname: dashboard.example.com
    service: http://127.0.0.1:5000

  - service: http_status:404
```

---

# Create DNS Route

```bash id="a7n0uh"
cloudflared tunnel route dns dashboard-tunnel dashboard.example.com
```

---

# Flask Application

Example:

```python id="vsg0ca"
app.run(host="127.0.0.1", port=5000)
```

---

# Supervisor Setup

Create:

```bash id="qarfmq"
sudo nano /etc/supervisor/conf.d/dashboard.conf
```

Example:

```ini id="q2zyap"
[program:dashboard]
directory=/home/USER/apps/project
command=/home/USER/apps/venv/bin/python app.py

autostart=true
autorestart=true

stderr_logfile=/var/log/dashboard.err.log
stdout_logfile=/var/log/dashboard.out.log

user=USER
environment=PYTHONUNBUFFERED=1
```

Reload:

```bash id="fjhqij"
sudo supervisorctl reread
sudo supervisorctl update
```

---

# Install cloudflared as Service

Create config location:

```bash id="nj2w4l"
sudo mkdir -p /etc/cloudflared
```

Copy files:

```bash id="26nv0p"
sudo cp ~/.cloudflared/config.yml /etc/cloudflared/

sudo cp ~/.cloudflared/YOUR-TUNNEL-ID.json /etc/cloudflared/
```

Update config path:

```yaml id="g6s4ui"
credentials-file: /etc/cloudflared/YOUR-TUNNEL-ID.json
```

Install service:

```bash id="qqp4e1"
sudo cloudflared service install
```

Start service:

```bash id="ax9js0"
sudo systemctl enable cloudflared
sudo systemctl restart cloudflared
```

Verify:

```bash id="5qf46g"
systemctl status cloudflared
```

---

# Final Result

Public URL:

```text id="8o7u73"
https://dashboard.example.com
```

Fully automated:

* Flask app auto starts
* Cloudflare Tunnel auto reconnects
* HTTPS enabled
* No public ports exposed

---

# Security Recommendations

Recommended:

* Use Cloudflare Zero Trust Access
* Keep Flask app bound to localhost
* Do not expose internal monitoring publicly

---

# License

MIT License
