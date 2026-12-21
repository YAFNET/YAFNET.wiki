# Hosting YAF.NET v4 on Linux with nginx

This guide runs YAF.NET on a Linux server without Docker:

* **Kestrel**, the web server built into ASP.NET Core, runs the forum and listens only on `localhost`.
* **systemd** starts the forum at boot and restarts it if it stops.
* **nginx** is the reverse proxy in front of it: it handles HTTPS and forwards the requests to Kestrel.

This is the setup Microsoft recommends for ASP.NET Core on Linux, see [Host ASP.NET Core on Linux with Nginx](https://learn.microsoft.com/aspnet/core/host-and-deploy/linux-nginx). The commands below are for Debian / Ubuntu; other distributions work the same way with their own package manager.

> [!TIP]
> Prefer containers? [Docker](Docker) is the quicker way to run YAF.NET on Linux.

## STEP 1. Install the ASP.NET Core Runtime

Install the **ASP.NET Core Runtime 11.0** (or **10.0** for YAF.NET v4.1.0 and later) as described in [Install .NET on Linux](https://learn.microsoft.com/dotnet/core/install/linux) for your distribution, e.g. on Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y aspnetcore-runtime-11.0
dotnet --list-runtimes
```

The output must contain `Microsoft.AspNetCore.App 11.0.x` (or `10.0.x` with `aspnetcore-runtime-10.0` for v4.1.0 and later).

## STEP 2. Copy the files

1. Download the package for your database from the [releases page](https://github.com/YAFNET/YAFNET/releases), e.g. `YAF.Sqlite-vX.X.X.zip`. The same packages are used on Windows and Linux. On an **ARM64** server (e.g. a Raspberry Pi) use `YAF.SqliteData-vX.X.X.zip` for SQLite (Microsoft.Data.Sqlite, see [SQLite: two packages](Installation-YAF.NET-v4.x.x#sqlite-two-packages)); its connection string has no `Version=3`.
2. Create a user for the forum and unzip the package to `/var/www/yafnet`:

   ```bash
   sudo useradd --system --create-home --home-dir /var/lib/yafnet --shell /usr/sbin/nologin yafnet
   sudo mkdir -p /var/www/yafnet
   sudo unzip YAF.Sqlite-vX.X.X.zip -d /var/www/yafnet
   sudo chown -R yafnet:yafnet /var/www/yafnet
   sudo chmod -R u+rwX,go+rX,go-w /var/www/yafnet
   ```

> [!IMPORTANT]
> Don't skip the `chmod`. `unzip` applies the file and folder permissions stored in the zip file, and these can be missing write access. `chown` only changes the owner, not the permissions. Without write access the forum can't create folders like `App_Data/Search_Data` (search index, `wwwroot/Search_Data` before v4.2.2) or save uploads, and fails with errors such as `Access to the path '/var/www/yafnet/App_Data/Search_Data' is denied`.
>
> `u+rwX,go+rX,go-w` gives the forum user read and write access, everybody else read-only access. The capital `X` sets the execute (open) permission only on folders, not on files.

The forum user needs a home folder: ASP.NET Core stores its data protection keys in `~/.aspnet/DataProtection-Keys`. Without them, all users are logged out every time the forum restarts.

> [!NOTE]
> File names on Linux are case-sensitive. When you move images and uploads from an older Windows installation, copy them into `wwwroot/images` and `wwwroot/uploads` (lower case).

## STEP 3. Edit appsettings.json

Edit `/var/www/yafnet/appsettings.json` as described in [Installation](Installation-YAF.NET-v4.x.x#step-4-edit-appsettingsjson). Two settings are different behind nginx:

* `UseHttpsRedirection`: set it to `false`. nginx redirects HTTP to HTTPS.
* SQLite: use an absolute path to a folder the forum user can write to, e.g.

  ```json
  "DefaultConnection": "Data Source=/var/lib/yafnet/yafnet.db;Version=3;"
  ```

## STEP 4. Create the systemd service

Create `/etc/systemd/system/yafnet.service`:

```ini
[Unit]
Description=YAF.NET forum
After=network.target

[Service]
WorkingDirectory=/var/www/yafnet
ExecStart=/usr/bin/dotnet /var/www/yafnet/YAF.dll
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=yafnet
User=yafnet
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=ASPNETCORE_URLS=http://127.0.0.1:5000
Environment=DOTNET_NOLOGO=true

[Install]
WantedBy=multi-user.target
```

* `ASPNETCORE_URLS` lets Kestrel listen only on `localhost`, so the forum can only be reached through nginx.
* nginx runs on the same host, so the forum trusts its `X-Forwarded-For` and `X-Forwarded-Proto` headers automatically: it gets the real client address and knows that the original request was HTTPS.

> [!NOTE]
> YAF.NET v4.0.10 and older ignore `X-Forwarded-Proto` and create `http://` links behind nginx. For these versions add `Environment=ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` to the service, see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare#yafnet-v4010-and-older).

Start the service and check that it runs:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now yafnet
sudo systemctl status yafnet
```

## STEP 5. Configure nginx

Install nginx (`sudo apt-get install -y nginx`) and create `/etc/nginx/sites-available/yafnet`. Replace `forum.example.com` with your domain:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name forum.example.com;

    # maximum upload size, should be at least the "Max File Size" in the host settings
    client_max_body_size 10m;

    location / {
        proxy_pass         http://127.0.0.1:5000;
        proxy_http_version 1.1;

        # WebSockets for the real-time notifications and the chat (SignalR)
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection $connection_upgrade;

        proxy_set_header   Host $host;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable the site and reload nginx:

```bash
sudo ln -s /etc/nginx/sites-available/yafnet /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## STEP 6. HTTPS

Get a free certificate from [Let's Encrypt](https://letsencrypt.org) with [Certbot](https://certbot.eff.org). Certbot adds the HTTPS configuration and the redirect from HTTP to HTTPS to the nginx site:

```bash
sudo apt-get install -y certbot python3-certbot-nginx
sudo certbot --nginx -d forum.example.com
```

HTTPS is required for [push notifications](Push-Notifications) and for installing the forum as an app (PWA).

## STEP 7. Run the installation wizard

Open `https://forum.example.com`. You are redirected to the installation wizard, which creates the database tables and the admin account.

## Updating

```bash
sudo systemctl stop yafnet
# back up /var/www/yafnet and the database first
sudo unzip -o YAF.Sqlite-vX.X.X.zip -d /var/www/yafnet -x appsettings.json
sudo chown -R yafnet:yafnet /var/www/yafnet
sudo chmod -R u+rwX,go+rX,go-w /var/www/yafnet
sudo systemctl start yafnet
```

`-x appsettings.json` keeps your settings. `unzip` applies the permissions from the zip file again, so run `chown` and `chmod` after every update. The database is upgraded automatically on the next start.

## Logs

```bash
sudo journalctl -u yafnet -f
```

See [Troubleshooting](Troubleshooting) for common problems.

## Alternative: Caddy

[Caddy](https://caddyserver.com) can replace nginx and gets the HTTPS certificate automatically. WebSockets and the `X-Forwarded-*` headers work without extra settings. The whole configuration (`/etc/caddy/Caddyfile`) is:

```caddyfile
forum.example.com {
    reverse_proxy 127.0.0.1:5000
}
```

Steps 1 to 4 and 7 are the same.
