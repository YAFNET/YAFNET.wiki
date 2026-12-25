# Troubleshooting YAF.NET v4

## Where to find the logs

| Where | What |
|-------|------|
| **Admin > Event Log** | Errors and events of the running forum: exceptions, spam detections, banned users, mail errors, ... |
| **IIS: stdout log** | Errors during startup, before the forum can write to its database. Turned off by default, see below. |
| **Linux (systemd): `journalctl -u yafnet`** | Console output of the forum, including startup errors. See [Hosting on Linux with nginx](Hosting-on-Linux-with-nginx#logs). |
| **Docker: `docker compose logs yafnet`** | Console output of the forum container. See [Docker](Docker#common-commands). |

### Turn on the stdout log under IIS

1. Create a `logs` folder in the forum folder and give the application pool identity write access to it.
2. In the `web.config` of the forum, set `stdoutLogEnabled` to `true`:

   ```xml
   <aspNetCore processPath="dotnet" arguments=".\YAF.dll" stdoutLogEnabled="true" stdoutLogFile=".\logs\stdout" hostingModel="inprocess" />
   ```

3. Open the forum again and look at the newest file in `logs`.

Turn the log off again when you are done. It isn't rotated and grows without limit.

## IIS error pages

| Error | Cause and solution |
|-------|--------------------|
| **HTTP Error 500.19** (error code `0x8007000d`) | The ASP.NET Core Module is missing. Install the [ASP.NET Core Hosting Bundle](https://learn.microsoft.com/aspnet/core/host-and-deploy/iis/hosting-bundle?view=aspnetcore-11.0) and restart IIS (`iisreset`). If you installed IIS after the Hosting Bundle, run the Hosting Bundle installer again (repair). |
| **HTTP Error 500.31** - Failed to load ASP.NET Core runtime | The .NET runtime is missing. Install the ASP.NET Core Hosting Bundle for .NET 11 (v4.1.0 and later also run with the Hosting Bundle for .NET 10). |
| **HTTP Error 500.30** - ASP.NET Core app failed to start | The forum crashed during startup, usually because of an invalid `appsettings.json` (e.g. a missing comma) or a wrong connection string. Turn on the stdout log to see the exception. |
| **HTTP Error 502.5** - Process Failure | Same as 500.30 for the out-of-process hosting model. |
| **HTTP Error 403.14** - Forbidden | The site doesn't point to the forum folder, or the ASP.NET Core Module isn't installed. |

See also [Troubleshoot ASP.NET Core on IIS](https://learn.microsoft.com/aspnet/core/test/troubleshoot-azure-iis).

## Common problems

### The installation wizard can't connect to the database

* Check `ConnectionStrings:DefaultConnection` and that `BoardConfiguration:ConnectionProviderName` matches your database, see [BoardConfiguration Settings](BoardConfiguration-Settings#database).
* SQL Server: add `TrustServerCertificate=True;` to the connection string if the server doesn't have a trusted certificate. The connection is encrypted by default.
* SQL Server with `Integrated Security=True` under IIS: the forum connects as the application pool identity (e.g. `IIS APPPOOL\YourAppPool`). That login needs access to the database.
* SQLite: the forum user needs write access to the database file **and** its folder.

### Users are logged out after every restart

ASP.NET Core can't store its data protection keys, so they are lost on every restart.

* **IIS:** in the advanced settings of the application pool, set **Load User Profile** to `True`.
* **Linux:** the user the forum runs as needs a home folder, see [Hosting on Linux with nginx](Hosting-on-Linux-with-nginx#step-2-copy-the-files).
* **Docker:** the keys are lost when the container is recreated, e.g. by an update, if they are not in a volume. The compose files have the volume `yaf-keys` for them since v4.2.3; to add it to an older file see [Upgrade YAF.NET v4 - Docker](Upgrade-YAF.NET-v4.x.x#compose-files-before-v423).

### "429 Too Many Requests"

The [rate limiter](BoardConfiguration-Settings#security) blocked the requests. Either `RateLimiterPermitLimit` is too low (use at least `100`), or all users share the address of a reverse proxy, see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare).

### All users have the same IP address

The forum runs behind a reverse proxy or CDN that isn't trusted, see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare).

### Links in emails start with http:// instead of https://

The forum runs behind a proxy that handles HTTPS, see [Reverse proxy and Cloudflare - HTTPS at the proxy](Reverse-Proxy-and-Cloudflare#https-at-the-proxy-http-or-https-links).

### No emails are sent

* Check the `MailConfiguration` section in `appsettings.json` (`Host`, `Port`, `UserName`, `Password`).
* Send a test email from **Admin > Mail** with **Send Test**.
* Errors when sending mails are written to the **Event Log**.

### Real-time notifications or the chat don't work behind a proxy

They use SignalR with WebSockets. The proxy has to forward the `Upgrade` and `Connection` headers, see the nginx configuration in [Hosting on Linux with nginx](Hosting-on-Linux-with-nginx#step-5-configure-nginx). Under IIS, install the **WebSocket Protocol** feature.

### Uploads fail for larger files

Check the **Max File Size** in the host settings, and the upload limit of your proxy (nginx: `client_max_body_size`, default 1 MB).

### "Lock obtain timed out" or "Access to the path ... is denied" on Linux

For example (the search index is in `App_Data/Search_Data` since v4.2.2, in `wwwroot/Search_Data` before):

```
The search index folder "/var/www/yafnet/App_Data/Search_Data" cannot be written by the user "yafnet" the forum runs as (...).
```

or in older versions:

```
Lock obtain timed out: SharingNativeFSLock@/var/www/yafnet/wwwroot/Search_Data/write.lock:
System.IO.IOException: Cannot create directory: /var/www/yafnet/wwwroot/Search_Data
---> System.UnauthorizedAccessException: Access to the path '/var/www/yafnet/wwwroot/Search_Data' is denied.
```

The forum user can't write to the forum folder. `unzip` applies the permissions stored in the zip file, which can be missing write access, and `chown` alone doesn't change them. Fix the owner and the permissions, then restart the forum:

```bash
sudo chown -R yafnet:yafnet /var/www/yafnet
sudo chmod -R u+rwX,go+rX,go-w /var/www/yafnet
sudo systemctl restart yafnet
```

Do this after every update as well, see [Hosting on Linux with nginx](Hosting-on-Linux-with-nginx#step-2-copy-the-files). If you changed the folder of the search index with [`SearchIndexFolder`](BoardConfiguration-Settings#search-index-folder-422), the forum user needs write access to that folder as well.

### Images, avatars or uploads are missing after moving from Windows to Linux

File names on Linux are case-sensitive. The folders must be named `wwwroot/images` and `wwwroot/uploads`.

## Still stuck?

Ask in the [YAF.NET support forum](https://forum.yetanotherforum.net/). Include the YAF.NET version, the database, the hosting (IIS, Linux, Docker) and the error message from the logs.
