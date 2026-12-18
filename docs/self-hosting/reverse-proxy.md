---
sidebar_position: 5
---

# Reverse Proxy

This guide shows how to put Linkwarden behind an NGINX reverse proxy with HTTPS.

It assumes:

- Linkwarden is already running on the same server
- Linkwarden is reachable locally at `http://127.0.0.1:3000`
- you want to publish it at `https://app.example.com`
- you are using Ubuntu

If Linkwarden is running on a different host or port, replace `127.0.0.1:3000` everywhere below.

:::note

If you have not installed Linkwarden yet, follow the [Setup](/self-hosting/setup) guide first and confirm that the app works locally before adding a reverse proxy.

:::

## What You Will End Up With

After finishing this guide:

- `https://app.example.com` will open Linkwarden
- NGINX will proxy requests to your local Linkwarden app
- Certbot will manage the TLS certificate for you

## Prerequisites

You will need:

- a server with Linkwarden already running
- a domain or subdomain such as `app.example.com`
- access to your DNS provider
- ports `80` and `443` open on the server

## 1. Create a DNS Record

Create an `A` record for your app hostname and point it at your server's public IP address.

Example:

- Type: `A`
- Name: `app`
- Value: `203.0.113.10`

Wait for the record to resolve before continuing.

You can verify it with:

```bash
dig app.example.com +short
```

## 2. Install NGINX and Certbot

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
```

## 3. Allow Web Traffic Through the Firewall

If you use UFW:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
```

You can verify the firewall status with:

```bash
sudo ufw status
```

## 4. Create an NGINX Site

Create a new site file:

```bash
sudo nano /etc/nginx/sites-available/linkwarden
```

Paste this configuration and replace `app.example.com` with your own hostname:

```nginx
server {
  listen 80;
  listen [::]:80;
  server_name app.example.com;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Forwarded "";
    proxy_cache_bypass $http_upgrade;
  }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/linkwarden /etc/nginx/sites-enabled/linkwarden
```

Test the config:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

At this point, visiting `http://app.example.com` should already open Linkwarden.

## 5. Issue a TLS Certificate

Run Certbot:

```bash
sudo certbot --nginx -d app.example.com
```

Certbot will:

- request a certificate
- update the NGINX config
- redirect HTTP traffic to HTTPS

After it finishes, your site should be available at:

```text
https://app.example.com
```

You can test automatic renewal with:

```bash
sudo certbot renew --dry-run
```

## 6. Update Linkwarden's Environment Variables

Edit your `.env` file and set (an older `.env` can set `NEXTAUTH_URL=https://app.example.com/api/v1/auth` instead of `BETTER_AUTH_URL`):

```bash
BETTER_AUTH_URL=https://app.example.com
BASE_URL=https://app.example.com
```

`BASE_URL` is especially useful if you use email features such as password reset or verification emails.

After changing the environment variables, restart Linkwarden.

For Docker users:

```bash
docker compose down
docker compose up -d
```

For manual installs, restart the processes you use to run Linkwarden.

## 7. Keep Port 3000 Private {#keep-port-3000-private}

With NGINX in front, nothing else should reach Linkwarden directly. A visitor who skips the proxy can send their own `X-Forwarded-For` header and get around the [sign-in limits](#sign-in-limits).

For Docker, publish the port on the server itself only. In `docker-compose.yml`, change:

```yaml
ports:
  - 3000:3000
```

to:

```yaml
ports:
  - 127.0.0.1:3000:3000
```

Then restart it with `docker compose up -d`. The UFW rules above don't cover this, because Docker's published ports skip UFW.

For manual installs, make sure your firewall doesn't allow port `3000`. With UFW enabled and only the rules above, it doesn't.

## 8. Verify Everything

Check the following:

- `https://app.example.com` loads correctly
- you can sign in
- links, collections, and settings pages load normally
- the browser shows a valid TLS certificate
- from another machine, `http://<your server's IP>:3000` doesn't load

## Sign-in limits

In production, each client address gets 3 attempts every 10 seconds at each way of signing in: the login page, the apps and the browser extension, the older login route some scripts use, the password prompts in the settings, and starting an SSO login. Each of these counts separately. The rest of `/api/v1/auth` allows 100 requests every 10 seconds.

Linkwarden reads the client address from the `X-Forwarded-For` header, and only uses it when the header holds a single address. With the NGINX config above it always does, because `$remote_addr` replaces whatever the visitor sent with the address NGINX got the connection from. When the header holds more than one address, Linkwarden can't tell clients apart and puts all of them in one shared count.

Older versions of this guide used `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`, which adds to the header the visitor sent. Sign-in still works with it, but a visitor who sends an `X-Forwarded-For` of their own lands in the shared count and can use it up for everyone else in it. Change that line to `proxy_set_header X-Forwarded-For $remote_addr;` and reload NGINX.

A client that reaches Linkwarden without going through the proxy can send a made-up address of its own and get a fresh count every time, which is why [port 3000 has to stay private](#keep-port-3000-private).

If another proxy sits in front of NGINX, NGINX sees that proxy's address, and everyone coming through it shares a count. Behind Cloudflare's proxy, see [NGINX behind Cloudflare's proxy](#nginx-behind-cloudflare). For another proxy, use NGINX's [`real_ip` module](https://nginx.org/en/docs/http/ngx_http_realip_module.html) the same way, with that proxy's addresses and the header it puts the visitor's address in.

If people are told to wait ("Too many requests" or "Too many attempts") while signing in and nobody is guessing passwords, check the above, or set `DISABLE_AUTH_RATE_LIMIT=true` to turn the limits off.

## Optional: Cloudflare

If you use Cloudflare:

- point the DNS record at your server
- once the origin certificate is working, enable proxying if you want to hide the origin IP
- set SSL/TLS mode to `Full (strict)`
- with proxying on, set up [NGINX behind Cloudflare's proxy](#nginx-behind-cloudflare)

### NGINX behind Cloudflare's proxy {#nginx-behind-cloudflare}

With proxying on, visitors reach NGINX through Cloudflare's addresses, so with the config above, everyone coming through the same Cloudflare address would share one [sign-in limit](#sign-in-limits). Have NGINX take the visitor's address from Cloudflare's `CF-Connecting-IP` header instead, but only on connections from Cloudflare. Inside the `server` block that has `location /`, add one `set_real_ip_from` line for each range listed on [cloudflare.com/ips](https://www.cloudflare.com/ips/):

```nginx
set_real_ip_from 173.245.48.0/20;
# ...the rest of Cloudflare's IPv4 and IPv6 ranges
real_ip_header CF-Connecting-IP;
```

NGINX then uses the visitor's address as `$remote_addr`, which the `X-Forwarded-For` line passes on to Linkwarden. Make sure that line is `proxy_set_header X-Forwarded-For $remote_addr;`, as in the config above.

Cloudflare sets `CF-Connecting-IP` itself, so visitors can't change it, and a connection that doesn't come from Cloudflare keeps its own address. Nobody can choose the address they're counted under. If Cloudflare changes its ranges, update the list to match.

If you later add a dedicated user content host for preserved HTML, continue with the [User Content Domain](/self-hosting/user-content-domain) guide.
