# Upgrade YAF.NET v4 to a newer v4 version

This page describes how to update an existing YAF.NET v4 installation to a newer v4 release, e.g. from v4.0.9 to v4.0.11. Coming from an older version? See [Upgrade from v3 to v4](Upgrade-to-YAF-v4) or [Upgrade from 1.x or 2.x to v4](Upgrade-from-YAF-v2-to-v4) instead.

An update replaces the program files of the forum. Your settings (`appsettings.json`), the database and the uploaded files are kept. **The database is upgraded automatically** on the first request after the update: the forum compares the version stored in the database with its own version and runs the missing migrations. There is no separate upgrade wizard.

> [!WARNING]
> A database that was upgraded can't be used with the older version anymore. To go back, restore the backup from step 2.

## STEP 1. Check the new version

1. The version check on **Admin > Admin Index** shows your version and the latest stable version, with a link to the download.
2. Read the release notes of **every** version between yours and the new one on the [releases page](https://github.com/YAFNET/YAFNET/releases). They list changed settings and breaking changes, see also [Notes for specific versions](#notes-for-specific-versions) below.
3. Check whether the new version needs a newer .NET version:

   | YAF.NET           | .NET               |
   |-------------------|--------------------|
   | v4.0.0 - v4.0.2   | .NET 9             |
   | v4.0.3 - v4.0.10  | .NET 10            |
   | v4.0.11           | .NET 11            |
   | v4.1.0 and later | .NET 10 or .NET 11 |

   From v4.1.0 the same package runs on .NET 10 and on .NET 11: it targets .NET 10 and uses .NET 11 when only .NET 11 is installed. Coming from v4.0.11 you don't have to change anything.

   If the .NET version changes, install the new runtime **before** you update the files:

   * **IIS:** the [ASP.NET Core Hosting Bundle](https://dotnet.microsoft.com/download/dotnet/11.0) of the new version, then restart IIS (`iisreset`).
   * **Linux:** the new `aspnetcore-runtime-X.0` package, see [Hosting on Linux with nginx](Hosting-on-Linux-with-nginx#step-1-install-the-aspnet-core-runtime).
   * **Docker:** nothing to do, the image contains the runtime.

## STEP 2. Back up

1. **Back up the database.** Since v4.0.11 you can use **Host > Database > Database Backup > Backup now** and download the zip, see [Database Backup](Database-Backup). Otherwise use the tools of your database.
2. **Back up the forum folder**, at least:

   | File / folder | Why |
   |---------------|-----|
   | `appsettings.json` | Your connection string, mail and board settings. The package contains a default `appsettings.json` that would replace yours. |
   | `web.config` (IIS) | Only if you changed it, e.g. turned on `stdoutLogEnabled`. The package contains a default `web.config`. |
   | `wwwroot/uploads`, `wwwroot/images` | Attachments, album images, avatars, logos, category, forum and medal images. With `StaticFilesRoot` or `MultiBoardFolders` they are in sub folders, see [BoardConfiguration Settings](BoardConfiguration-Settings#files-and-folders). |
   | The SQLite database file | With SQLite and the default connection string (`Data Source=yafnet.db`) the database is `yafnet.db` **in the forum folder**. |
   | `wwwroot/css/themes/[your theme]` | Your own theme, see [Themes](Customization). |
   | `App_Data/Backups` | The backups of Host > Database > Database Backup (default `BackupFolder`). |

## STEP 3. Replace the files

Download the package for **your database** from the [releases page](https://github.com/YAFNET/YAFNET/releases) (e.g. `YAF.SqlServer-v4.0.11.zip`) and copy its content over the existing installation. **Don't overwrite your `appsettings.json`** (and your `web.config` if you changed it).

Don't delete the forum folder first: the package doesn't contain your uploads, images, own themes or the SQLite database, they are kept when you copy the new files over the old ones. Images in the package with the same name as yours (e.g. `wwwroot/images/Logos/YAFLogo.svg`) are replaced, so give your own images their own names.

> [!NOTE]
> The themes included in YAF.NET are replaced by the update. If you changed one of them, your changes are lost: restore the theme from your backup and build it again for the new version, or better [create your own theme](Customization).

### Windows with IIS

The forum locks its files while it runs, so stop it first:

1. Put a file named `app_offline.htm` into the forum folder. The ASP.NET Core Module stops the forum and shows the content of this file to the visitors (e.g. "The forum is being updated, please come back in a few minutes."). Alternatively, stop the application pool in IIS Manager.
2. Unzip the package into an empty temporary folder, delete the `appsettings.json` (and the `web.config` if you keep yours) from it, and copy the rest into the forum folder, overwriting the existing files. In PowerShell:

   ```powershell
   Expand-Archive YAF.SqlServer-v4.0.11.zip -DestinationPath C:\Temp\yaf-update
   Remove-Item C:\Temp\yaf-update\appsettings.json
   Copy-Item C:\Temp\yaf-update\* C:\inetpub\yafnet -Recurse -Force
   ```

3. Delete the `app_offline.htm` (or start the application pool again).

### Linux

See [Hosting on Linux with nginx - Updating](Hosting-on-Linux-with-nginx#updating): stop the service, unzip with `-x appsettings.json`, run `chown` and `chmod` again, and start the service.

### Docker

An update pulls the new image and recreates the container. Everything in a volume is kept: the database (`mssql-data`, `mysql-data`, `postgresql-data` or `sqlite-data`), the uploads (`yaf-uploads`), the images (`yaf-images`), the backups (`yaf-backups`) and the keys of the login cookies (`yaf-keys`, since v4.2.3). The environment variables in the compose file are kept as well. An update is:

```bash
docker compose -f docker-compose-SqlServer.yml pull
docker compose -f docker-compose-SqlServer.yml up -d
```

#### Compose files before v4.2.3

They don't store the keys that protect the login cookies, so every update logs out all users. Add the volume `yaf-keys` to the `yafnet` service and to the `volumes` section at the end of the compose file:

```yaml
services:
  yafnet:
    volumes:
      - yaf-keys:/root/.aspnet/DataProtection-Keys
      ...
volumes:
  yaf-keys:
  ...
```

The users have to log in one last time after this change.

#### Compose files before v4.1.0

> [!WARNING]
> The compose files before v4.1.0 **didn't store `wwwroot/uploads` and `wwwroot/images` in a volume**. They are in the container, and recreating the container deletes them: all attachments, album images, avatars and your own logos are lost.

Check the `volumes` of the `yafnet` service in your compose file. If `yaf-uploads` and `yaf-images` are missing, copy the files out of the running container before the update (the name of the container may differ, see `docker ps`):

```bash
docker cp yafnet:/app/wwwroot/uploads ./uploads
docker cp yafnet:/app/wwwroot/images ./images
```

Then either copy them back after every update:

```bash
docker compose -f docker-compose-SqlServer.yml pull
docker compose -f docker-compose-SqlServer.yml up -d
docker cp ./uploads/. yafnet:/app/wwwroot/uploads/
docker cp ./images/. yafnet:/app/wwwroot/images/
```

or, better, store them in volumes as the current compose files do, so the next updates keep them automatically. Add to the `yafnet` service and to the `volumes` section at the end of the compose file:

```yaml
services:
  yafnet:
    volumes:
      - yaf-uploads:/app/wwwroot/uploads
      - yaf-images:/app/wwwroot/images
      ...
volumes:
  yaf-uploads:
  yaf-images:
  ...
```

Run `pull` and `up -d`, and copy the files you saved into the new volumes once (the two `docker cp` commands above). From then on an update is only:

```bash
docker compose -f docker-compose-SqlServer.yml pull
docker compose -f docker-compose-SqlServer.yml up -d
```

See [Docker](Docker#common-commands). Without the volume `yaf-keys` users have to log in again after an update of the container, see [Troubleshooting](Troubleshooting#users-are-logged-out-after-every-restart).

### Integrated into your own ASP.NET Core application

Update all `YAFNET.*` NuGet packages (`YAFNET.RazorPages`, `YAFNET.Data.*`, `YAFNET.UI.Chat`) to the **same** new version, build and deploy your application as usual. If the new version needs a newer .NET version, change the `TargetFramework` of your project as well. See [Integration into an existing ASP.NET Core application](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application).

## STEP 4. Compare the appsettings.json

New versions can add new settings. They have defaults, so a missing setting doesn't stop the forum. Compare your `appsettings.json` with the one of the new package and copy the new settings you want to change into yours. All settings are described on the [BoardConfiguration Settings](BoardConfiguration-Settings) page.

## STEP 5. Start the forum

Open the forum in your browser. The first request upgrades the database; with a large database this can take a while, so wait and don't reload the page.

Then check:

* The version check on **Admin > Admin Index** shows the new version.
* **Admin > Event Log** contains no errors from the upgrade.
* If styles or scripts look broken, reload the page without the browser cache (`Ctrl` + `F5`).

If the forum doesn't start, see [Troubleshooting](Troubleshooting), e.g. **HTTP Error 500.31** means the .NET runtime of the new version is missing (step 1).

## Notes for specific versions

| Version | Notes |
|---------|-------|
| v4.2.2 | The search index is moved from `wwwroot/Search_Data` to `App_Data/Search_Data`, change it with the new setting [`SearchIndexFolder`](BoardConfiguration-Settings#search-index-folder-422). The user the forum runs as (IIS: the application pool identity) needs write access to `App_Data`, otherwise the index stays in the old folder. All posts are indexed again once after the update; on a large board the search doesn't find all posts until this is finished. |
| v4.2.0 | The print view of topics is only open for registered users (before: everyone), change it with **Print View Permissions:** in [Host Settings > Permission](Admin-Host-Settings#permission). The new moderation log is visible for registered users and members can appeal against moderation decisions, see [Moderation log and appeals](Admin-Host-Settings#moderation-log-and-appeals-420). |
| v4.1.0 | Runs on **.NET 10 or .NET 11**: a server with only .NET 10 (LTS) doesn't need .NET 11 anymore, a server with .NET 11 keeps working. |
| v4.0.11 | Needs **.NET 11** (install the new Hosting Bundle / runtime first). New public URLs (`/topic/1/name`, ...): the old URLs redirect permanently to the new ones. The thanks button is replaced by reactions, existing thanks are shown as *love*. New [Database Backup](Database-Backup) page. Custom themes are built with the [theme kit](Customization). |
| v4.0.10 | All users have to log in again once after the update. Behind a reverse proxy or CDN in a public network (e.g. Cloudflare), add its addresses to the new setting [`TrustedProxies`](BoardConfiguration-Settings#security), otherwise all users get the address of the proxy, see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare). Run **Admin > ReIndex** once, to remove hidden post content from the search index. Custom BBCode rules that implement `IReplaceRule` directly must be changed to the new async methods. |
| v4.0.3  | Needs **.NET 10**. |
