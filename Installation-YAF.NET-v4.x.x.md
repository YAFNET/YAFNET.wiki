# Installation of YAF.NET v4.x.x

> [!TIP]
> The fastest way to try YAF.NET is [Docker](Docker): one command starts the forum together with its database. For Linux without Docker, see [Hosting on Linux with nginx](Hosting-on-Linux-with-nginx).

## Requirements

* [.NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0) or [.NET 11.0](https://dotnet.microsoft.com/download/dotnet/11.0) Runtime (ASP.NET Core Runtime); v4.0.11 needs .NET 11, v4.1.0 and later run on both
* One of the supported databases: Microsoft SQL Server (2012 or later), MySQL / MariaDB, PostgreSQL or SQLite
* An SMTP server for registration mails, password resets and notifications

> [!IMPORTANT]
> To run YAF.NET under IIS, the [ASP.NET Core Module / Hosting Bundle](https://learn.microsoft.com/aspnet/core/host-and-deploy/iis/hosting-bundle?view=aspnetcore-11.0) must be installed on the server.

## STEP 1. Unzip

Download the install package for your database from the [releases page](https://github.com/YAFNET/YAFNET/releases) and unzip it into the folder the forum will run from.

| Database | Package |
|----------|---------|
| Microsoft SQL Server | `YAF.SqlServer-vX.X.X.zip` |
| MySQL / MariaDB | `YAF.MySql-vX.X.X.zip` |
| PostgreSQL | `YAF.PostgreSQL-vX.X.X.zip` |
| SQLite | `YAF.Sqlite-vX.X.X.zip` (System.Data.SQLite) or `YAF.SqliteData-vX.X.X.zip` (Microsoft.Data.Sqlite) |

### SQLite: two packages

Since v4.1.0 there are two SQLite packages. Both use the same database file format, so a forum can switch between them.

| Package | Provider | `ConnectionProviderName` | Connection string | Use it |
|---------|----------|--------------------------|-------------------|--------|
| `YAF.Sqlite` | System.Data.SQLite | `System.Data.SQLite` | `Data Source=yafnet.db;Version=3;` | the default package |
| `YAF.SqliteData` | Microsoft.Data.Sqlite | `Microsoft.Data.Sqlite` | `Data Source=yafnet.db` | on **ARM64**: Windows on ARM, Apple silicon, Raspberry Pi; also on x64 |

The settings of each package are in its `appsettings.json`. To switch a forum to the other package, unzip the other package into a **new** folder (the data provider of the old package must not stay in the forum folder), copy your `appsettings.json`, the `wwwroot/uploads` and `wwwroot/images` folders and the database file into it (see [Update](Upgrade-YAF.NET-v4.x.x)), and change `ConnectionProviderName` and the connection string.

## STEP 2. Configure IIS

Skip this step if you don't use IIS.

1. Create a new website, or an application below an existing website, that points to the folder from step 1. See [Host ASP.NET Core on Windows with IIS](https://learn.microsoft.com/aspnet/core/host-and-deploy/iis/).
2. Set the **.NET CLR version** of the application pool to **No Managed Code**.
3. Give the application pool identity write access to the `wwwroot/uploads`, `wwwroot/images` and `App_Data` folders (and to the database file when you use SQLite). The search index (since v4.2.2) and the database backups are stored in `App_Data`; create the folder if it doesn't exist.

## STEP 3. Create the database

Create an empty database and a database user with permission to create tables. With SQLite the database file is created automatically.

When the forum starts for the first time, it detects the empty database and the installation wizard creates the tables.

## STEP 4. Edit appsettings.json

1. `ConnectionStrings:DefaultConnection`: the connection string to your database. The `appsettings.json` contains an example for each database.
2. `BoardConfiguration:ConnectionProviderName`: the provider for your database, see [BoardConfiguration Settings](BoardConfiguration-Settings#database).
3. `MailConfiguration`: your SMTP server (`Host`, `Port` and, if the server needs authentication, `UserName` and `Password`).
4. (Optional) `VapidConfiguration`: a public and a private key to turn on browser push notifications. You can generate a key pair at [yetanotherforum.net/Vapid-Keys](https://yetanotherforum.net/Vapid-Keys). Push notifications are turned off while the keys are empty. See [Push notifications](Push-Notifications).
5. (Optional) `BoardConfiguration`: all other settings are described on the [BoardConfiguration Settings](BoardConfiguration-Settings) page.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "data source=(local);initial catalog=yafnet;Integrated Security=True;TrustServerCertificate=True;"
  },
  "MailConfiguration": {
    "UserName": "",
    "Password": "",
    "Host": "localhost",
    "Port": 25
  },
  "VapidConfiguration": {
    "PublicKey": "",
    "PrivateKey": ""
  },
  "BoardConfiguration": {
    "ConnectionProviderName": "Microsoft.Data.SqlClient",
    ...
  }
}
```

> [!NOTE]
> If the forum runs behind a reverse proxy or CDN in a public network (e.g. Cloudflare), add its addresses to [`TrustedProxies`](BoardConfiguration-Settings#security). Otherwise all users get the address of the proxy. See [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare).

## STEP 5. Run the installation wizard

Open the forum in your browser, e.g. `https://localhost/`. You are redirected to the installation wizard (`/Install/Install`), which:

1. checks the database connection,
2. creates the database tables,
3. creates the board and the admin account.

Since v4.1.0 the forum can also install itself without the wizard, with the values of the wizard in the `appsettings.json`, the user secrets or environment variables: see [Install without the wizard](BoardConfiguration-Settings#install-without-the-wizard-410).

If something goes wrong, see [Troubleshooting](Troubleshooting).
