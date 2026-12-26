# Upgrade from YAF.NET 1.x or 2.x to YAF.NET v4.x.x

> [!TIP]
> Already on v3? See [Upgrade from v3 to v4](Upgrade-to-YAF-v4). Already on v4? See [Upgrade YAF.NET v4 to a newer v4 version](Upgrade-YAF.NET-v4.x.x).

You can upgrade **directly** to v4, you don't have to install v3 first. The first start of v4 upgrades the database, and it also moves the users, passwords and roles of the old ASP.NET membership to ASP.NET Core Identity.

| Your version | What to do |
|--------------|------------|
| 2.x | Follow this page. |
| 0.9.9 to 1.9.6 | Follow this page. Before 1.9.1 you need **v4.2.4 or newer**. |
| Older than 0.9.9 | A direct upgrade isn't possible. [Upgrade to v2.31.16](Upgrade-(from-Version-1.9.1.8-or-earlier)) first, then follow this page. |

> [!IMPORTANT]
> Use **v4.2.2 or newer**. Older v4 versions have errors in the upgrade from 1.x and 2.x, and before v4.2.0 the default [password settings](#step-5-check-the-password-settings) didn't match the passwords of 2.x.

## What happens to the users

| Old forum | v4 |
|-----------|----|
| Users of the YAF.NET membership provider (tables `yaf_prov_...`) or of the ASP.NET membership provider (tables `aspnet_...`) | Imported with user name, e-mail, password, approval and lockout. The profile (e.g. location, birthday, home page) is only imported from the YAF.NET provider. |
| Roles and their members | Imported. |
| Users of 1.x before the membership provider (e.g. 1.9.1) | Get a new account with their old password and profile. Users without a name or an e-mail address don't get one. |

The passwords are only stored as hashes, so they can't be converted during the upgrade. The old hash is kept, and v4 checks it with the old method at the first login. After that it is replaced by a new, secure hash. The users don't notice anything, **if the password settings are right**: see [step 5](#step-5-check-the-password-settings).

> [!NOTE]
> The `aspnet_...` tables must be in the same database, and have the same owner (`dbo`), as the tables of the forum. Tables in another database are not imported, copy them into the database of the forum before the upgrade.

## STEP 1. Backup

1. **Back up your database.** An upgraded database can't be used with the old version anymore.
2. Back up all files of your existing installation. You need the `web.config`, `app.config`, `db.config` and `mail.config` in steps 4 and 5.

Try the upgrade with a copy of the database first, and check that you can log in with an old password.

## STEP 2. Unzip v4 into a new folder

1. Check the [requirements](Installation-YAF.NET-v4.x.x#requirements). Under IIS, install the [ASP.NET Core Hosting Bundle](https://learn.microsoft.com/aspnet/core/host-and-deploy/iis/hosting-bundle?view=aspnetcore-11.0).
2. Download the package for SQL Server (`YAF.SqlServer-vX.X.X.zip`) from the [releases page](https://github.com/YAFNET/YAFNET/releases). YAF.NET 1.x and 2.x only ran on SQL Server; to change to another database, see [Move to another database](#move-to-another-database).
3. Unzip it into a **new, empty folder**. None of the old program files are used anymore, also not the old themes and language files.
4. Configure IIS as in [step 2 of the installation](Installation-YAF.NET-v4.x.x#step-2-configure-iis). The application pool must be set to **No Managed Code** and needs write access to `wwwroot/uploads`, `wwwroot/images` and `App_Data`.

**Don't open the forum yet.**

## STEP 3. Copy the images and uploads

Copy the content of these folders of the old forum:

| Old folder | New folder |
|------------|------------|
| `uploads` | `wwwroot/uploads` |
| `Images` | `wwwroot/images` |

> [!WARNING]
> Copy the `uploads` **before** the first start. The upgrade renames the files of the attachments, and it can only do that once. If they were missing, see [Attachments are missing](#attachments-are-missing).

## STEP 4. Move the settings to appsettings.json

| Old file | Old setting | `appsettings.json` |
|----------|-------------|--------------------|
| `db.config` | connection string `yafnet` | `ConnectionStrings:DefaultConnection` |
| `mail.config` | `<smtp>` | `MailConfiguration` |
| `app.config` | `YAF.BoardID` | `BoardConfiguration:BoardID` |
| `app.config` | `YAF.DatabaseObjectQualifier` | `BoardConfiguration:DatabaseObjectQualifier` |
| `app.config` | `YAF.DatabaseOwner` | `BoardConfiguration:DatabaseOwner` |

In 1.9.1 and older the connection string is in the `yafnet.config`.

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

* Add `TrustServerCertificate=True;` if your SQL Server doesn't have a trusted certificate: v4 encrypts the connection by default.
* The `DatabaseObjectQualifier` must be the same as before, otherwise v4 doesn't find the old tables and opens the installation wizard. Don't run the wizard then, correct the setting.
* The mail settings must work: users whose password can't be moved need **Forgot Password**.

All other settings are described on the [BoardConfiguration Settings](BoardConfiguration-Settings) page.

## STEP 5. Check the password settings

Open the **old** `web.config` and look for the `<membership>` node. In a standard installation of 1.9.4 to 2.x it looks like this:

```xml
<membership defaultProvider="YafMembershipProvider" hashAlgorithmType="SHA1">
  <providers>
    <clear />
    <add name="YafMembershipProvider" applicationName="YetAnotherForum" connectionStringName="yafnet"
         requiresUniqueEmail="true" useSalt="true" type="YAF.Providers.Membership.YafMembershipProvider" />
  </providers>
</membership>
```

**If yours has `hashAlgorithmType="SHA1"` and neither `hashHex` nor `hashCase`, there is nothing to do**: these are the defaults of v4. A forum of 1.9.1 or older without a `<membership>` node doesn't need any settings either.

Otherwise, add the values of the provider that is set as `defaultProvider` to the `BoardConfiguration`:

| `<membership>` in the `web.config` | `BoardConfiguration` | If it is missing in the `web.config` |
|------------------------------------|----------------------|-------------------------------------|
| `hashAlgorithmType` | `LegacyMembershipHashAlgorithmType`: `MD5`, `SHA1`, `SHA256`, `SHA384` or `SHA512` | [Check the database](#find-out-the-format-of-the-passwords) |
| `hashCase` (of the provider) | `LegacyMembershipHashCase`: `None`, `Upper` or `Lower` | `None` |
| `hashHex` (of the provider) | `LegacyMembershipHashHex`: `true` or `false` | `false` |

For example, `hashAlgorithmType="SHA1"` with `hashCase="Upper" hashHex="true"` becomes:

```json
"BoardConfiguration": {
  ...
  "LegacyMembershipHashAlgorithmType": "SHA1",
  "LegacyMembershipHashCase": "Upper",
  "LegacyMembershipHashHex": true
}
```

> [!WARNING]
> Don't copy this example if your `web.config` doesn't have these values. With wrong settings nobody can log in with an old password.

### Find out the format of the passwords

If you don't have the old `web.config` anymore, look into the database (before the upgrade):

```sql
-- YAF.NET membership provider
SELECT PasswordFormat, LEN(Password) AS Length, COUNT(*) AS Users,
    MIN(CASE WHEN PasswordFormat = 1 THEN Password END) AS Example
FROM yaf_prov_Membership GROUP BY PasswordFormat, LEN(Password);

-- ASP.NET membership provider
SELECT PasswordFormat, LEN(Password) AS Length, COUNT(*) AS Users,
    MIN(CASE WHEN PasswordFormat = 1 THEN Password END) AS Example
FROM aspnet_Membership GROUP BY PasswordFormat, LEN(Password);
```

A query fails if your forum didn't use that provider.

| `PasswordFormat` | Meaning | Can the users log in? |
|------------------|---------|-----------------------|
| `0` | Clear text | Yes, without any settings. |
| `1` | Hashed | Yes, with the right settings (see the next table). |
| `2` | Encrypted with the `machineKey` of the `web.config` | No, they need [a new password](#passwords-that-cant-be-moved). |

The length of a hash shows the algorithm. A hash that only consists of the characters `0-9` and `A-F` is hex:

| Algorithm | Length, not hex (`LegacyMembershipHashHex`: `false`) | Length, hex (`true`) |
|-----------|------------------------------------------------------|----------------------|
| `MD5` | 24 | 32 |
| `SHA1` | 28 | 40 |
| `SHA256` | 44 | 64 |
| `SHA384` | 64 | 96 |
| `SHA512` | 88 | 128 |

If the hash is hex, set `LegacyMembershipHashCase` to `Upper` or `Lower`; v4 ignores the case of a hex hash. If it isn't hex, use `None`.

### Passwords that can't be moved

These users have to set a new password with **Forgot Password** on the login page:

* Encrypted passwords (`passwordFormat="Encrypted"`), e.g. with the `recommended-azure.web.config` of older 2.x versions.
* Hashes with another algorithm, e.g. `HMACSHA256`. ASP.NET 4 can use it for the ASP.NET membership provider if the `web.config` has no `hashAlgorithmType`.
* Hashes without a salt (a provider without `useSalt="true"`) or with `hashRemoveChars`.

If most of your users have encrypted passwords, you can [upgrade to v3.2.x](Upgrade-an-Existing-YAF.NET-Installation) first and keep the `<machineKey>` of the old `web.config`: v3 can still check encrypted passwords, and replaces each one with a new hash when the user logs in. Upgrade to v4 when enough users have logged in.

Tell the users before the upgrade, and check that the e-mail address of your own admin account is right.

## STEP 6. Start the forum

Open the forum in your browser. The first request upgrades the database. With a large forum this can take several minutes, so wait and don't stop the application.

Then check:

1. **Log in with an old account and its old password**, best with a normal user too. If it doesn't work, see [below](#old-passwords-dont-work).
2. **Admin > Event Log** contains no errors from the upgrade, e.g. attachments that couldn't be renamed.
3. Open a topic with attachments, and check the avatars.
4. Check the roles of the admins and moderators, see [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions).
5. Send a test mail, see [Mail Testing](Admin-Mail-and-Notifications#mail-testing).

Keep the `LegacyMembership...` settings after the upgrade. They are needed until every user has logged in once.

## If something goes wrong

### Old passwords don't work

Correct the settings in [step 5](#step-5-check-the-password-settings) and restart the forum. You don't have to repeat the upgrade: the old hash is kept until the user logs in successfully.

The upgraded users are in the table `yaf_AspNetUsers`. An old password is stored there as `hash|format|salt` in the column `PasswordHash`, so you can still look up the format and the length of the hash:

```sql
SELECT TOP 10 UserName, PasswordHash FROM yaf_AspNetUsers WHERE PasswordHash LIKE '%|1|%';
```

After 10 failed logins an account is locked for 15 minutes. An account that was locked in the old forum stays locked until an admin unlocks it, see [Edit User](Admin-Users-Roles-and-Permissions#edit-user).

### Attachments are missing

The upgrade renames the files of the attachments in `wwwroot/uploads`. If the files weren't there, restore the database backup, copy the files and start the forum again. Or rename the files yourself, with the values of the table `yaf_Attachment`:

| Old name | New name |
|----------|----------|
| `(MessageID).(FileName).yafupload` | `u(UserID)-(AttachmentID).(FileName).yafupload` |

The upgrade sets the `MessageID` in this table to 0, so take the `MessageID` from the backup of the database.

### Other errors

See [Troubleshooting](Troubleshooting).

## Move to another database

To move the forum to PostgreSQL, MySQL / MariaDB or SQLite at the same time, use the [YAFNET.DbConverter](Database-Converter#upgrade-an-old-forum). It upgrades a backup of a forum of 1.9.6 or newer. Steps 2 to 5 of this page are also needed then, with the package and the connection string of the new database.

## See also

* [Upgrade from v3 to v4](Upgrade-to-YAF-v4)
* [BoardConfiguration Settings](BoardConfiguration-Settings#legacy-membership-migration)
* [web.config changes from v2 to v3](Web.Config-changes) (only for the upgrade to v3)
