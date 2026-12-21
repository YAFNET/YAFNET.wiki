# Upgrade an existing installation to YAF.NET v3.2.x

> [!NOTE]
> This page is for upgrading to the latest YAF.NET **v3** (.NET Framework 4.8.1). To upgrade to v4, see [Upgrade from v3 to v4](Upgrade-to-YAF-v4) or [Upgrade from 1.x or 2.x to v4](Upgrade-from-YAF-v2-to-v4) (v3 isn't needed in between).

## STEP 1. Backup

1. **Back up your database.**
2. Back up all files of your existing installation.

## STEP 2. Remove the old files

Remove the following folders from your forum root folder:

* `bin`
* `controls`
* `Content`
* `editors`
* `install`
* `languages`
* `pages`
* `resources`
* `Scripts`
* `themes`

> [!WARNING]
> Don't delete the `Images` and `Uploads` folders. They contain your avatars, logos and attachments.

## STEP 3. Unzip

Download the upgrade package from the [releases page](https://github.com/YAFNET/YAFNET/releases) and unzip it into the forum root folder. The YAF.NET `bin` folder **must** be in your application root.

## STEP 4. Update the web.config

Migrate your `web.config` with the [migration tool](https://yetanotherforum.net/MigrationTool).

If you upgrade from v2.x, see also the [list of web.config changes from v2.30.16 to v3.2.14](Web.Config-changes).

## STEP 5. Automatic database upgrade

Start the forum. It detects the old database version and upgrades the database automatically.
