# Upgrade from YAF.NET 3.x (or earlier) to YAF.NET v4.x.x

> [!TIP]
> Already on v4? See [Upgrade YAF.NET v4 to a newer v4 version](Upgrade-YAF.NET-v4.x.x).

YAF.NET v4 runs on ASP.NET Core (.NET 10 or .NET 11) instead of the .NET Framework. The database is upgraded automatically, but the files are completely different, and the settings move from the `web.config` to the `appsettings.json`.

> [!IMPORTANT]
> To run YAF.NET under IIS, the [ASP.NET Core Module / Hosting Bundle](https://learn.microsoft.com/aspnet/core/host-and-deploy/iis/hosting-bundle?view=aspnetcore-11.0) must be installed on the server, and the application pool must be set to **No Managed Code**.

## STEP 1. Backup

1. **Back up your database.**
2. Back up all files of your existing installation, including the `web.config` and the other `.config` files. You need their settings in step 5.

## STEP 2. Remove the old files

Remove the following folders and files from your forum root folder. **Keep the `Images` and `uploads` folders** - you move them in step 4.

Folders:

* `App_Browsers`
* `bin`
* `Content`
* `controls`
* `Dialogs`
* `install`
* `languages`
* `Modules`
* `Pages`
* `Resources`
* `Scripts`

Files:

* `default.aspx`
* `error.aspx`
* `Global.asax`
* `UrlRewriter.config`
* `web.config`, `app.config`, `db.config`, `mail.config` (after you have backed them up)

## STEP 3. Unzip

Download the v4 install package for your database from the [releases page](https://github.com/YAFNET/YAFNET/releases) and unzip it into the forum root folder.

## STEP 4. Move the images and uploads

Copy the content of your old `Images` and `uploads` folders into the `wwwroot/images` and `wwwroot/uploads` folders. This keeps your avatars, logos, category and forum images, medals and attachments.

## STEP 5. Move the settings to appsettings.json

The connection string, the mail settings and the app settings move from the `.config` files to the `appsettings.json`.

| v3 (`web.config` / `db.config` / `app.config`)      | v4 (`appsettings.json`)                          |
|-----------------------------------------------------|--------------------------------------------------|
| connection string `yafnet` in `<connectionStrings>` | `ConnectionStrings:DefaultConnection`            |
| `<mailSettings><smtp>`                              | `MailConfiguration`                              |
| `YAF.*` keys in `<appSettings>`                     | `BoardConfiguration` (without the `YAF.` prefix) |

For example, this connection string from the `db.config`:

```xml
<add name="yafnet" connectionString="data source=localhost;initial catalog=yafnet;Integrated Security=True" providerName="System.Data.SqlClient" />
```

becomes:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "data source=localhost;initial catalog=yafnet;Integrated Security=True;TrustServerCertificate=True;"
  },
  "MailConfiguration": {
    "UserName": "",
    "Password": "",
    "Host": "localhost",
    "Port": 25
  },
  "BoardConfiguration": {
    "BoardID": 1,
    "ConnectionProviderName": "Microsoft.Data.SqlClient",
    "DatabaseObjectQualifier": "yaf_",
    "DatabaseOwner": "dbo",
    ...
  }
}
```

> [!NOTE]
> SQL Server: v4 uses `Microsoft.Data.SqlClient`, which encrypts the connection by default. Add `TrustServerCertificate=True;` if your SQL Server doesn't have a trusted certificate.

A description of all settings can be found on the [BoardConfiguration Settings](BoardConfiguration-Settings) page.

### Legacy membership settings

Only needed if your forum was **originally installed with a version before 3.0** (ASP.NET Membership provider). If the `app.config` of your 3.x installation contains the `YAF.LegacyMembership...` keys, copy them to the `BoardConfiguration`. Otherwise users with old passwords can't log in.

| v3 `app.config` key                     | v4 `BoardConfiguration` setting     |
|-----------------------------------------|-------------------------------------|
| `YAF.LegacyMembershipHashAlgorithmType` | `LegacyMembershipHashAlgorithmType` |
| `YAF.LegacyMembershipHashCase`          | `LegacyMembershipHashCase`          |
| `YAF.LegacyMembershipHashHex`           | `LegacyMembershipHashHex`           |

```json
"BoardConfiguration": {
  ...
  "LegacyMembershipHashAlgorithmType": "SHA1",
  "LegacyMembershipHashCase": "Upper",
  "LegacyMembershipHashHex": true
}
```

## STEP 6. Automatic database upgrade

Start the forum. It detects the old database version and upgrades the database automatically.

If something goes wrong, see [Troubleshooting](Troubleshooting).
