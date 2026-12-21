# Upgrade from version 1.9.1.8 (or earlier) to YAF.NET v2.31.16

> [!NOTE]
> This page is only for very old forums. From 1.9.1 or newer you can upgrade directly to v4, see [Upgrade from 1.x or 2.x to v4](Upgrade-from-YAF-v2-to-v4). With an older version, upgrade to v2.31.16 with this page first, and then to v4.

## STEP 1. Backup

1. **Back up your database.**
2. Back up all files of your existing installation.

## STEP 2. Remove the old files

Remove the following folders from your forum root folder:

* `bin`
* `classes`
* `controls`
* `defs`
* `editors`
* `install`
* `language`
* `pages`
* `template`
* `themes`
* `Web References`

> [!WARNING]
> Don't delete the `images` and `Uploads` folders.

## STEP 3. Unzip

Unzip the v2.31.16 upgrade package into the forum root folder. The YAF.NET `bin` folder **must** be in your application root.

## STEP 4. Update the config files

1. Migrate your `web.config` with the [migration tool](https://yetanotherforum.net/MigrationTool).
2. Copy `configs\db.config` to the folder of the `web.config` and enter your connection string. Until now it was set in the `yafnet.config`:

   ```xml
   <connstr>user id=xxx;pwd=xxx;data source=(local);initial catalog=yafnet;timeout=90</connstr>
   ```

   In the `db.config` it becomes:

   ```xml
   <add name="yafnet" connectionString="user id=xxx;pwd=xxx;data source=(local);initial catalog=yafnet;timeout=90" providerName="System.Data.SqlClient" />
   ```

3. Copy `configs\app.config` and `configs\mail.config` to the folder of the `web.config`.
4. Enter your SMTP server in the `mail.config`.

## STEP 5. Automatic database upgrade

Start the forum. It detects the old database version and upgrades the database automatically.
