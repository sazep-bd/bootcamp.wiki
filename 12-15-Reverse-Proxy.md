# 12.15 Reverse Proxy (Nginx and Caddy)

## What is a Reverse Proxy?

A reverse proxy sits between clients (browsers) and your backend server(s). Instead of clients connecting directly to your Node.js app on port 3000, they connect to the proxy on port 80/443, and the proxy forwards requests to your app.

**Why use a reverse proxy:**
- **SSL/TLS termination** — handle HTTPS certificates in one place
- **Load balancing** — distribute traffic across multiple app instances
- **Static file serving** — serve images/CSS/JS much faster than Node.js
- **Multiple apps on one server** — route `api.example.com` to one app, `app.example.com` to another
- **Security** — hide your app's actual port, add rate limiting, block bad requests
- **Caching** — cache responses to reduce backend load
- **WebSocket support** — proxy WebSocket connections alongside HTTP

```
Client → Reverse Proxy (port 80/443) → Your App (port 3000)
                                      → Another App (port 4000)
                                      → Static Files (/var/www/html)
```

> **Video:** [Nginx Explained in 100 Seconds](https://www.youtube.com/watch?v=JKxlsvZXG7c) — Fireship

> **Video:** [Caddy vs Nginx](https://www.youtube.com/watch?v=3E0BiX8r_CI) — NetworkChuck

---

## Nginx Setup

### Installation

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nginx

# macOS (for local testing)
brew install nginx

# Verify
nginx -v
# nginx version: nginx/1.24.0

# Start
sudo systemctl start nginx
sudo systemctl enable nginx  # Start on boot
```

### Basic Server Block (Virtual Host)

Nginx config files live in `/etc/nginx/`. The main structure:

```
/etc/nginx/
├── nginx.conf              ← Main config (rarely edit)
├── sites-available/        ← All site configs
│   ├── default
│   └── myapp.conf
├── sites-enabled/          ← Symlinks to active configs
│   └── myapp.conf → ../sites-available/myapp.conf
└── conf.d/                 ← Alternative: drop configs here
```

### Proxy to Node.js App on Port 3000

**/etc/nginx/sites-available/myapp.conf:**

```nginx
server {
    listen 80;
    server_name myapp.example.com;

    # Proxy all requests to Node.js
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable the site:

```bash
# Create symlink to enable
sudo ln -s /etc/nginx/sites-available/myapp.conf /etc/nginx/sites-enabled/

# Test config (ALWAYS do this before reloading)
sudo nginx -t
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# Reload (no downtime)
sudo nginx -s reload
```

### SSL with Let's Encrypt (Certbot)

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate (automatically modifies your Nginx config)
sudo certbot --nginx -d myapp.example.com

# Auto-renewal (certbot sets up a timer automatically)
sudo certbot renew --dry-run
```

After certbot runs, your config becomes:

```nginx
server {
    listen 443 ssl;
    server_name myapp.example.com;

    ssl_certificate /etc/letsencrypt/live/myapp.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/myapp.example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# HTTP → HTTPS redirect (certbot adds this automatically)
server {
    listen 80;
    server_name myapp.example.com;
    return 301 https://$host$request_uri;
}
```

### WebSocket Proxying

The basic config above already supports WebSocket due to the `Upgrade` and `Connection` headers. For a dedicated WebSocket path:

```nginx
location /ws {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_read_timeout 86400;  # Keep WebSocket alive (24h)
}
```

### Multiple Apps on Subdomains

```nginx
# API server
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# Frontend app
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://localhost:5173;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# Admin dashboard
server {
    listen 80;
    server_name admin.example.com;

    location / {
        proxy_pass http://localhost:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Serving Static Files Directly

Nginx serves static files much faster than Node.js:

```nginx
server {
    listen 80;
    server_name myapp.example.com;

    # Serve static files directly (bypass Node.js)
    location /static/ {
        root /var/www/myapp;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Everything else goes to Node.js
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## Caddy Setup

Caddy is a modern web server that's dramatically simpler than Nginx and includes automatic HTTPS out of the box (no certbot needed).

### Installation

```bash
# Ubuntu/Debian
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy

# macOS
brew install caddy

# Verify
caddy version
```

### Caddyfile Syntax

Caddy uses a simple, human-readable config file called `Caddyfile`:

**/etc/caddy/Caddyfile:**

```caddyfile
myapp.example.com {
    reverse_proxy localhost:3000
}
```

That's it. Seriously. Compare that to the Nginx config above. Caddy will:
- Listen on port 80 and 443
- Automatically obtain an SSL certificate from Let's Encrypt
- Automatically redirect HTTP → HTTPS
- Automatically renew the certificate before it expires

### Reverse Proxy

```caddyfile
myapp.example.com {
    reverse_proxy localhost:3000
}
```

### Multiple Sites

```caddyfile
api.example.com {
    reverse_proxy localhost:3000
}

app.example.com {
    reverse_proxy localhost:5173
}

admin.example.com {
    reverse_proxy localhost:4000
}
```

### Static Files + API

```caddyfile
myapp.example.com {
    # Serve static files
    handle /static/* {
        root * /var/www/myapp
        file_server
    }

    # Everything else → Node.js
    handle {
        reverse_proxy localhost:3000
    }
}
```

### WebSocket Support

Caddy proxies WebSocket connections automatically — no extra config needed. The `reverse_proxy` directive handles it.

### Load Balancing

```caddyfile
myapp.example.com {
    reverse_proxy localhost:3000 localhost:3001 localhost:3002 {
        lb_policy round_robin
    }
}
```

### Headers and Security

```caddyfile
myapp.example.com {
    # Security headers
    header {
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
    }

    reverse_proxy localhost:3000
}
```

### Local Development (No SSL)

For local development without a real domain:

```caddyfile
:80 {
    reverse_proxy localhost:3000
}

# Or use localhost (Caddy generates a local CA cert)
localhost {
    reverse_proxy localhost:3000
}
```

---

## Docker Compose with Reverse Proxy

### Nginx + Node.js App

**docker-compose.yml:**

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:secret@db:5432/myapp
    depends_on:
      - db

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certbot/conf:/etc/letsencrypt:ro
    depends_on:
      - app

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

**nginx.conf:**

```nginx
upstream app {
    server app:3000;
}

server {
    listen 80;
    server_name myapp.example.com;

    location / {
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy + Node.js App

**docker-compose.yml:**

```yaml
services:
  app:
    build: .
    expose:
      - "3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:secret@db:5432/myapp
    depends_on:
      - db

  caddy:
    image: caddy:2-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - app

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
  caddy_data:
  caddy_config:
```

**Caddyfile:**

```caddyfile
myapp.example.com {
    reverse_proxy app:3000
}
```

Notice how much simpler the Caddy version is — no separate nginx.conf, no certbot container, auto-SSL just works.

---

## When to Use Which

| Criteria | Nginx | Caddy |
|----------|-------|-------|
| **SSL setup** | Manual (certbot) | Automatic (built-in Let's Encrypt) |
| **Config complexity** | Verbose but powerful | Minimal, human-readable |
| **Performance** | Slightly faster (C, battle-tested) | Very fast (Go, modern) |
| **Community/Docs** | Massive (most tutorials use Nginx) | Growing (excellent official docs) |
| **Advanced features** | More modules, more control | Simpler, covers 90% of use cases |
| **Memory usage** | Lower | Slightly higher |
| **WebSocket config** | Requires explicit headers | Automatic |
| **Load balancing** | Full-featured | Basic but sufficient |
| **Best for** | Production with complex routing | Projects that want simplicity + auto-SSL |

**Recommendation:**
- **Use Caddy** for new projects, small-to-medium deployments, and when you want zero-hassle SSL
- **Use Nginx** when you need maximum performance tuning, complex routing logic, or your team already knows it
- **AWS alternative:** If you're on AWS, ALB (Application Load Balancer) and CloudFront handle SSL termination, load balancing, and caching — you may not need a self-managed proxy at all

---

## AWS Alternatives: When You Don't Need a Self-Managed Proxy

On AWS, managed services replace most reverse proxy tasks:

| Reverse Proxy Task | AWS Equivalent |
|-------------------|----------------|
| SSL termination | ALB + ACM (free SSL certificates) |
| Load balancing | ALB (Application Load Balancer) |
| Static file serving | CloudFront + S3 |
| Multiple apps routing | ALB path-based/host-based routing |
| Caching | CloudFront |
| Rate limiting | WAF (Web Application Firewall) |

You'd still use Nginx/Caddy if:
- You're on a VPS (DigitalOcean, Hetzner, Linode)
- You want to avoid AWS vendor lock-in
- You're running Docker Compose on a single server
- You need full control over the proxy configuration

---

## Practice Exercises

1. **Nginx basic proxy:** Run an Express app on port 3000, configure Nginx to proxy traffic from port 80 to it. Verify you can access the app at `http://localhost` (port 80)

2. **Caddy basic proxy:** Do the same thing with Caddy — compare how much simpler the config is. Your entire Caddyfile should be ~3 lines

3. **Docker Compose full stack:** Create a `docker-compose.yml` with Caddy + Express + PostgreSQL. The Caddy container proxies to the Express container, which connects to PostgreSQL

4. **Auto-SSL with Caddy:** If you have a domain (even a free one from DuckDNS), point it at a server and watch Caddy auto-provision an SSL certificate — just use the domain name in your Caddyfile

---

## Summary

- A reverse proxy sits between clients and your app — handles SSL, load balancing, static files, routing
- **Nginx:** battle-tested, verbose config, needs certbot for SSL, most docs/tutorials online
- **Caddy:** modern, minimal config, automatic SSL, handles 90% of use cases with less effort
- Both can proxy WebSocket connections and serve multiple apps on one server
- Docker Compose works great with either — Caddy especially shines with auto-SSL
- On AWS, consider ALB + CloudFront before self-managing a proxy

---

**Next:** [12.16 Webhooks →](12-16-Webhooks)
