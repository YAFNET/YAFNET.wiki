# Board Configuration Settings

All settings of the `BoardConfiguration` section in the **appsettings.json** of YAF.NET v4, and the section [`OpenTelemetry`](#opentelemetry-423).

When you run YAF.NET with Docker, every setting can also be set as an environment variable, e.g. `BoardConfiguration__BoardID=1` (see [Docker](Docker#configuration)).

## General

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `BoardID` | integer | `1` | The ID of the board shown by this application. You can create as many boards as you want (Host > Boards); each one works as a separate forum with its own users. |
| `CategoryID` | integer | `0` | If set, the main page shows only this category. `0` shows all categories. |
| `AllowLoginAndLogoff` | boolean | `true` | Turns the forum's own log in / log off on or off. Set it to `false` if the main application handles the log in. |
| `HostManagesAccounts` | boolean | `false` | (4.1.0+) For a forum inside another application that manages the user accounts (e.g. the [Umbraco integration](Umbraco-Integration)). The login links go to `Account/Login?ReturnUrl=...` instead of opening the login box, so the application can redirect them to its own login page. Password recovery, password change, two-factor authentication, email change, account deletion, the admin password change and the user creation/import are hidden and blocked. The forum doesn't register its service worker and web manifest, the push notifications still work. See [Your application manages the accounts](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application#your-application-manages-the-accounts-410) and [Single sign-on](Single-Sign-On). |
| `GDPRControllerAddress` | string | empty | The email address shown on the privacy page in the GDPR section. |
| `UrlRewritingMode` | string | empty | How special characters in URLs are handled:<br>`Unicode` - replaces URL symbols with Unicode characters<br>`Translit` - replaces Unicode characters with ASCII characters<br>empty - replaces non-ASCII characters with dashes |

## Database

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `ConnectionProviderName` | string | empty | The database provider. Must match the data package you use:<br>`Microsoft.Data.SqlClient` - SQL Server<br>`MySql.Data.MySqlClient` - MySQL / MariaDB<br>`Npgsql Data Provider` - PostgreSQL<br>`System.Data.SQLite` - SQLite (package `YAFNET.Data.Sqlite`)<br>`Microsoft.Data.Sqlite` - SQLite with Microsoft.Data.Sqlite (package `YAFNET.Data.Sqlite.Data`, 4.1.0+), see [SQLite: two packages](Installation-YAF.NET-v4.x.x#sqlite-two-packages) |
| `DatabaseObjectQualifier` | string | `yaf_` | The prefix of all YAF.NET tables. Only change it if you know what you are doing. |
| `DatabaseOwner` | string | `dbo` | The owner (schema) of the YAF.NET database objects. Only change it if you know what you are doing. |
| `SqlCommandTimeout` | integer | `99999` | The SQL command timeout in seconds. `0` means unlimited. |

The connection string itself is set in `ConnectionStrings:DefaultConnection`.

## Files and folders

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `StaticFilesRoot` | string | empty | Loads uploads and images from a sub folder of `wwwroot`, e.g. `wwwroot/[StaticFilesRoot]/uploads`. Needed when YAF.NET is integrated as an area, e.g. `Forums/`. |
| `MultiBoardFolders` | boolean | `false` | Uses a separate folder for each board for uploads and images, e.g. `wwwroot/1/uploads` for board `1` (combined with `StaticFilesRoot`: `wwwroot/[StaticFilesRoot]1/uploads`). |
| `Area` | string | empty | The name of the Razor Pages area when YAF.NET is embedded into another application, e.g. `Forums`. See [Integration into an existing ASP.NET Core application](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application). |
| `PluginsFolder` | string | `Plugins` | (4.2.0+) The folder of the [plugins](Plugins), relative to the application folder. |
| `SearchIndexFolder` | string | `App_Data/Search_Data` | (4.2.2+) The folder of the [search index](#search-index-folder-422), relative to the application folder or an absolute path. The application needs write access, and the folder should not be in `wwwroot`. |

### Search index folder (4.2.2+)

The search index contains the texts of all posts, also of private forums. Up to v4.2.1 it was in `wwwroot/Search_Data`, since v4.2.2 it is outside of the web root in `App_Data/Search_Data`.

* **Update from an older version:** the forum moves the existing index into the new folder. If the new folder can't be written, the index stays in `wwwroot/Search_Data`: give the user the forum runs as write access to the new folder and restart the forum.
* **Change the folder later:** only the index in `wwwroot/Search_Data` is moved. In the new folder the index is created again from the posts; delete the old folder yourself.
* **Backup:** not needed. If the index is missing, all posts are indexed again automatically after the forum is started. This can take a while on a large board; until then the search doesn't find all posts.
* Each forum application needs its own folder, don't use the same one for two forums.

## Database backup

The settings of the database backup (Host > Database > Database Backup, since v4.0.11). See [Database Backup](Database-Backup) for the setup of each database and the limitations.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `BackupFolder` | string | `App_Data/Backups` | The folder where the backups are stored, as the application sees it. A relative path is relative to the application folder. The application needs write access, and the folder must not be in `wwwroot`. |
| `SqlServerBackupFolder` | string | empty | **SQL Server only:** the same backup folder as SQL Server sees it. SQL Server writes the backup file itself, on its own disk, so the folder must be shared with the application (e.g. a Docker volume mounted into both containers, or the same local folder). Without it, the backup is not available for SQL Server. |
| `PgDumpPath` | string | `pg_dump` | **PostgreSQL only:** the `pg_dump` program used for the backups, a full path or a name in the `PATH`. Its version must be the same or newer than the PostgreSQL server. |

## Security

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `UseHttpsRedirection` | boolean | `true` | Redirects HTTP requests to HTTPS ([HTTPS Redirection Middleware](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.httpspolicybuilderextensions.usehttpsredirection)). |
| `UseRateLimiter` | boolean | `true` | Turns on the [rate limiting middleware](https://learn.microsoft.com/aspnet/core/performance/rate-limit) for all forum pages and API calls. Requests above the limit get the status `429 Too Many Requests`. Admins and users with at least the number of posts set in Host Settings > *User Post Count to be ignored from Spam Check* are not limited. |
| `RateLimiterPermitLimit` | integer | `10` | The maximum number of requests per IP address per minute when `UseRateLimiter` is on. Must be greater than `0`. The `appsettings.json` of the install package sets it to `100`; lower values can block normal users. |
| `TrustedProxies` | string array | empty | Reverse proxies or CDNs in a public network whose `X-Forwarded-For` / `X-Real-IP` headers are used as the client address, as addresses or networks in CIDR notation, e.g. `["203.0.113.5", "173.245.48.0/20"]`. Proxies in loopback and private networks (same host, LAN, Docker) are always trusted. If you run behind a public proxy or CDN (e.g. Cloudflare) and don't add it here, all users get the address of the proxy, which breaks IP banning, the spam checks and the rate limiter. See [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare). |
| `XFrameOptions` | string | `SAMEORIGIN` | The `X-Frame-Options` header. It tells the browser whether your site may be shown in a frame, which protects against clickjacking. |
| `XContentTypeOptions` | string | `nosniff` | The `X-Content-Type-Options` header. It stops the browser from guessing (MIME-sniffing) the content type. `nosniff` is the only valid value. |
| `ReferrerPolicy` | string | `no-referrer` | The `Referrer-Policy` header. It controls how much information the browser sends to other sites when a user follows a link. |
| `ContentSecurityPolicy` | string | empty | The `Content-Security-Policy` header. It protects against XSS attacks by allowing content only from sources you list. Not sent when empty. |

## Install without the wizard (4.1.0+)

With the values of the installation wizard in the section `BoardConfiguration:Install`, the forum installs itself on the first request: it creates the tables, the board and the admin, before anyone can open the wizard. This is useful for Docker, scripts and test environments.

| Setting | Required | Description |
|---------|----------|-------------|
| `ForumName` | yes | The name of the forum. |
| `ForumEmail` | yes | The email address of the forum, the sender of the mails. |
| `AdminUserName` | yes | The name of the admin (host admin). Without it the section is not used and the wizard is shown. |
| `AdminEmail` | yes | The email address of the admin. |
| `AdminPassword` | yes | The password of the admin. It must meet the password rules of the forum. |
| `ForumDescription` | no | The description of the forum. |
| `Culture` | no | The language of the forum, one of the forum languages, e.g. `de-DE`. Default: `en-US`. |
| `ForumBaseUrlMask` | no | The address of the forum, e.g. `https://forum.example.com/`. Default: the address of the first request. |

```json
"BoardConfiguration": {
    "Install": {
        "ForumName": "My Forum",
        "ForumEmail": "forum@example.com",
        "AdminUserName": "admin",
        "AdminEmail": "admin@example.com",
        "AdminPassword": "..."
    }
}
```

Keep the password out of the `appsettings.json`: set it in the user secrets (development) or as an environment variable, e.g. `BoardConfiguration__Install__AdminPassword` (see [Docker](Docker#install-without-the-wizard)).

* The section is only used while no forum is installed. After the installation it is ignored, remove the password then.
* The database must exist and be reachable (with SQLite the file is created). Without a database connection the request shows the error, the next request tries again.
* If a value is missing, the culture is unknown or the installation fails (e.g. the password doesn't meet the password rules), the error is written to the log and the installation wizard is shown. The forum tries the installation from the configuration once after each start.

## Legacy membership migration

These settings are only needed if you upgrade a forum from a version **before 3.0**, which still used the ASP.NET Membership provider. The defaults match a standard installation of 2.x; change them only if the old `web.config` has other values, otherwise users can't log in with their old passwords. Skip them on a new installation.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `LegacyMembershipHashAlgorithmType` | string | `SHA1` | The hash algorithm of the old membership provider (`hashAlgorithmType`): `MD5`, `SHA1`, `SHA256`, `SHA384` or `SHA512`. |
| `LegacyMembershipHashCase` | string | `None` | The case of the old password hashes (`hashCase`): `Upper`, `Lower` or `None`. |
| `LegacyMembershipHashHex` | boolean | `false` | Whether the old password hashes are stored as hex (`hashHex`). |

Before v4.2.0 the defaults were `MD5` and `Upper`, which didn't match the passwords of 2.x.

See [Check the password settings](Upgrade-from-YAF-v2-to-v4#step-5-check-the-password-settings) for how to take the values from an old `web.config`, or [Legacy membership settings](Upgrade-to-YAF-v4#legacy-membership-settings) if you upgrade from v3.

## OpenTelemetry (4.2.3+)

The forum can send its traces, metrics and log entries with OTLP to an [OpenTelemetry](https://opentelemetry.io/) collector, e.g. Grafana, Jaeger, Seq or the .NET Aspire dashboard. It is off until you set an endpoint.

This is an own section of the `appsettings.json`, **next to** `BoardConfiguration`, not inside it:

```json
"OpenTelemetry": {
  "Endpoint": "http://localhost:4317",
  "Protocol": "Grpc",
  "ServiceName": "YetAnotherForum.NET"
},
"BoardConfiguration": {
  ...
}
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Endpoint` | string | empty | The full address of the collector, e.g. `http://localhost:4317`. Empty turns OpenTelemetry off. |
| `Protocol` | string | `Grpc` | `Grpc` (usually port 4317) or `HttpProtobuf` (usually port 4318). With `HttpProtobuf` enter the address without `/v1/traces`, it is added automatically. |
| `ServiceName` | string | `YetAnotherForum.NET` | The name of the forum in the monitoring tool. Use different names if you run more than one forum. |

With Docker set them as environment variables, e.g. `OpenTelemetry__Endpoint=http://collector:4317`. Restart the forum after a change.

The standard environment variables of OpenTelemetry work too: `OTEL_EXPORTER_OTLP_ENDPOINT` (turns it on as well), `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_EXPORTER_OTLP_HEADERS` (e.g. for an API key), `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`. `Endpoint`, `Protocol` and `ServiceName` of the `appsettings.json` are used first.

What is sent:

* **Traces:** the requests, the requests the forum sends to other servers, and every run of a background task (`Task ...`).
* **Metrics:** ASP.NET Core, the http client, the .NET runtime, and the metrics of the forum:

  | Metric | Description |
  |---|---|
  | `yaf.eventlog.entries` | The entries written to the event log, by `type` (e.g. `Error`) |
  | `yaf.eventlog.dropped` | The event log entries that were dropped because the database was too slow or not reachable |
  | `yaf.mail.sent` | The mails of the mail queue, by `outcome`: `sent`, `refused`, `retry`, `given_up` or `throttled` |

* **Log entries:** the log of the application, with the trace of the request they belong to.

An error page shows the trace id of the request as **Reference**: search for it in your monitoring tool, or in **Admin > Event Log**.

> [!NOTE]
> The traces and log entries can contain personal data, e.g. user names or addresses of pages. Keep that in mind if the collector belongs to another company.

## Example

```json
"BoardConfiguration": {
  "GDPRControllerAddress": "",
  "BoardID": 1,
  "CategoryID": 0,
  "ConnectionProviderName": "Microsoft.Data.SqlClient",
  "DatabaseObjectQualifier": "yaf_",
  "DatabaseOwner": "dbo",
  "MultiBoardFolders": false,
  "AllowLoginAndLogoff": true,
  "SqlCommandTimeout": 99999,
  "BackupFolder": "App_Data/Backups",
  "SearchIndexFolder": "App_Data/Search_Data",
  "URLRewritingMode": "Unicode",
  "UseHttpsRedirection": true,
  "UseRateLimiter": true,
  "RateLimiterPermitLimit": 100,
  "TrustedProxies": [],
  "XFrameOptions": "SAMEORIGIN",
  "XContentTypeOptions": "nosniff",
  "ReferrerPolicy": "no-referrer",
  "ContentSecurityPolicy": ""
}
```
