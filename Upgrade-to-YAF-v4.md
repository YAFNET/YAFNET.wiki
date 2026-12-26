# Upgrade from YAF.NET 3.x to YAF.NET v4.x.x

> [!TIP]
> Still on 1.x or 2.x? You can upgrade directly, see [Upgrade from 1.x or 2.x to v4](Upgrade-from-YAF-v2-to-v4). Already on v4? See [Upgrade YAF.NET v4 to a newer v4 version](Upgrade-YAF.NET-v4.x.x).

YAF.NET v4 runs on ASP.NET Core (.NET 10 or .NET 11) instead of the .NET Framework. The database is upgraded automatically, but the files are completely different, and the settings move from the `web.config` to the `appsettings.json`.

> [!IMPORTANT]
> From 3.0.0 to 3.1.2 you need **v4.2.4 or newer**, the upgrade of the database stops with an error in older v4 versions.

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

Only needed if your forum was **originally installed with a version before 3.0** (ASP.NET Membership provider). If the `app.config` of your 3.x installation contains the `YAF.LegacyMembership...` keys, copy them to the `BoardConfiguration`. Otherwise users who haven't logged in since the upgrade to v3 can't log in with their old password. If the keys don't exist, you don't need the settings: v3 and v4 have the same defaults (`SHA1`, `None`, `false`; in v4 since v4.2.0).

| v3 `app.config` key                     | v4 `BoardConfiguration` setting     |
|-----------------------------------------|-------------------------------------|
| `YAF.LegacyMembershipHashAlgorithmType` | `LegacyMembershipHashAlgorithmType` |
| `YAF.LegacyMembershipHashCase`          | `LegacyMembershipHashCase`          |
| `YAF.LegacyMembershipHashHex`           | `LegacyMembershipHashHex`           |

For example (use **your** values from the `app.config`):

```json
"BoardConfiguration": {
  ...
  "LegacyMembershipHashAlgorithmType": "SHA1",
  "LegacyMembershipHashCase": "Upper",
  "LegacyMembershipHashHex": true
}
```

Encrypted passwords (`passwordFormat="Encrypted"` in the old `web.config`) only work in v3. Users who haven't logged in to v3 yet have to use **Forgot Password** in v4. For how to find out the format of the passwords, see [Check the password settings](Upgrade-from-YAF-v2-to-v4#step-5-check-the-password-settings).

## STEP 6. Automatic database upgrade

Start the forum. It detects the old database version and upgrades the database automatically.

If something goes wrong, see [Troubleshooting](Troubleshooting).
