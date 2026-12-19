# Move a forum to another database (DbConverter)

The [YAFNET.DbConverter](https://github.com/YAFNET/YAFNET.DbConverter) moves a YAF.NET forum to a different type of database, e.g. from SQL Server to PostgreSQL or SQLite. It is a program with a window for Windows and Linux (x64). It can also [upgrade old forums](#upgrade-an-old-forum) on the way, and [convert other databases](#convert-other-databases).

| Database | Connection to the server | Backup file |
|----------|--------------------------|-------------|
| SQL Server | yes | `.bak` |
| PostgreSQL | yes | `.sql` script |
| MySQL / MariaDB | yes | `.sql` script |
| SQLite | not needed | the database file itself |

Each of them can be the source and the destination. The source is never changed.

> [!NOTE]
> The versions before 1.0 are pre-releases. Keep a backup of the old forum until you have checked the new one.

## Download and start

Download the file for your system from the [releases page](https://github.com/YAFNET/YAFNET.DbConverter/releases) and unpack it into a new folder. .NET doesn't have to be installed.

| System | File | Start |
|--------|------|-------|
| Windows | `YAFNET.DbConverter-win-x64.zip` | `YAFNET.DbConverter.exe` |
| Linux (with a desktop) | `YAFNET.DbConverter-linux-x64.tar.gz` | `./YAFNET.DbConverter` |

Keep all files together: the folder `forum` contains the program that creates and upgrades the forums.

The converter doesn't have to run on the server of the forum, but it must be able to reach the databases. If it can't, use [backup files](#use-backup-files).

## Move a forum

These steps move a forum with **YAF.NET 4.2.0** directly from one database to another.

> [!IMPORTANT]
> The source must have the database version of YAF.NET 4.2.0. If your forum is older, [update it](Upgrade-YAF.NET-v4.x.x) first, or let the converter [upgrade a copy](#upgrade-an-old-forum).

### STEP 1. Stop the old forum

Stop the website, so that no new posts are lost, and make a [backup](Database-Backup).

### STEP 2. Create an empty database

Create an empty database on the new server, and a user with permission to create tables. You don't need the installation wizard of the forum, the converter creates the tables. With SQLite, skip this step, the file is created too.

### STEP 3. Convert

1. Under **Source**, select the **Database type** and enter the connection string of the old database. You can copy it from the `appsettings.json` of the forum, or click **Create...**: enter the server and the user, click **Connect** and select the database. For SQLite, select the file with **Browse...**.
2. Do the same for the new database under **Destination**.
3. Keep **Replace the data of existing tables (a new forum is created if the database is empty)** selected.
4. Click **Start conversion** and confirm with **Replace data**.

The converter creates a new, empty forum with the same table prefix as the old one, and copies all rows. At the end it shows the number of the converted rows and tables, and a list of everything that could not be converted exactly.

> [!WARNING]
> If the destination already contains a forum, all of its data is replaced.

If the conversion fails or you click **Cancel**, the message tells you the state of the destination: it was not changed, or it contains a new, empty forum. In both cases you can start again. Only if the creation of the new forum itself was interrupted, you have to delete its tables first.

### STEP 4. Set up the new website

1. Download the package of YAF.NET 4.2.0 or newer **for the new database** and unzip it into a new folder, see [Installation](Installation-YAF.NET-v4.x.x#step-1-unzip).
2. Copy your settings from the old `appsettings.json`, and change these for the new database:

   | Setting | Value |
   |---------|-------|
   | `ConnectionStrings:DefaultConnection` | The connection string of the new database. |
   | `BoardConfiguration:ConnectionProviderName` | The provider of the new database, see [BoardConfiguration Settings](BoardConfiguration-Settings#database). |
   | `BoardConfiguration:DatabaseObjectQualifier` | The **same** table prefix as before (usually `yaf_`). |

3. Copy the folders `wwwroot/uploads` and `wwwroot/images` of the old forum. The attachments, avatars and logos in them are not part of the database.

With [Docker](Docker), use the image of the new database instead of the package.

### STEP 5. Start and check

Start the new forum and log in with a user of the old one; the users and passwords are the same. Check some topics, attachments and avatars. If the search finds nothing, click **Re-Index Search** in the [host settings](Admin-Host-Settings).

### Use another version of YAF.NET

The converter only creates forums with the version 4.2.0. To move a forum of another version without an upgrade, install the new forum yourself with the **same version and the same table prefix** as the old one, stop it, and then convert as in step 3. The data of the new installation is replaced.

## Use backup files

### The new server can't be reached

For example with a hosted database: select a backup file as **Destination**, and restore it on the new server yourself. It contains the whole forum with all tables and views. Click **Start conversion**, keep **All tables** selected and click **Convert**. Then continue with step 4.

| Destination | Restore it with |
|-------------|-----------------|
| SQL Server backup file | SQL Server Management Studio, or `RESTORE DATABASE` |
| PostgreSQL script | `psql -v ON_ERROR_STOP=1 -U postgres -d yafnet -f yafnet.sql` |
| MySQL / MariaDB script | `mysql --default-character-set=utf8mb4 --max-allowed-packet=1G -u root -p yafnet < yafnet.sql` |
| SQLite | Copy the file to the new server |

* The scripts must be run in an **empty** database.
* Only SQL Server itself can create a `.bak` file. So the converter also needs the connection string of any SQL Server where it may create a temporary database, e.g. a local one. The backup can only be restored on the same or a newer version of SQL Server.
* The `.bak` file is copied from the server to your computer. This needs the permission `ADMINISTER BULK OPERATIONS` and works up to 2 GB. Otherwise the file stays on the server, and the converter shows where.

### The old database is a backup file

Select the backup file as **Source**. The converter also needs the connection string of a server of the same type, e.g. on your own computer. It restores the backup there into a temporary database, and deletes it at the end. The other databases on this server are not changed.

| Source | Server | Create the file with |
|--------|--------|----------------------|
| SQL Server backup file | SQL Server, the same or a newer version | SQL Server Management Studio, or `BACKUP DATABASE` |
| PostgreSQL script | PostgreSQL | `pg_dump -U postgres --file=yafnet.sql yafnet` |
| MySQL / MariaDB script | The same one as the source: MySQL or MariaDB | `mysqldump -u root -p --result-file=yafnet.sql yafnet`, or phpMyAdmin |

* **SQL Server:** the server opens the `.bak` file itself, so the file must be on the same computer, in a folder the server can read. The user needs the server role `sysadmin`. On Windows, SQL Server Express LocalDB is the easiest way, as it can read all of your files:

  ```
  Data Source=(localdb)\MSSQLLocalDB;Integrated Security=True
  ```

  If the file contains several backups, the newest full one is used. Differential and log backups are ignored.
* **Scripts** must be encoded as UTF-8 and contain only one database. They can be compressed with gzip (`.sql.gz`).
* **pgAdmin** creates files with the format *Custom* by default. Select *Plain*, or convert the file with `pg_restore --file=yafnet.sql yafnet.backup`.

## Upgrade an old forum

The converter can upgrade forums from **YAF.NET 1.9.6 or newer** to 4.2.0 while it moves them. It only upgrades a copy, so the source must be a [backup file](#the-old-database-is-a-backup-file) or a SQLite database. For a forum on a server, create a backup file first.

1. Select the backup file or the SQLite database as **Source**, and an empty database as **Destination**.
2. Start the conversion as in step 3. With **Replace the data of existing tables** the copy is upgraded automatically if the destination is empty or has the version 4.2.0. With **Create new tables** or a backup file as destination, the converter asks: click **Upgrade**.
3. Set up the new website as in step 4. For the folders and settings of a v3 forum, see [Upgrade from v3 to v4](Upgrade-to-YAF-v4) (steps 4 and 5). If the forum was originally installed with a version before 3.0, you also need the [legacy membership settings](Upgrade-to-YAF-v4#legacy-membership-settings), otherwise users with old passwords can't log in.

* **SQL Server backups:** the upgrade needs SQL Server 2017 or newer as the server that restores the backup.
* **Forums older than 3.0 with attachments stored as files:** the upgrade changes the names of the files, but the converter only has the database. If it shows this message at the end, rename the files in the folder `uploads` yourself, with the values of the table `yaf_Attachment`:

  | Old name | New name |
  |----------|----------|
  | `(MessageID).(FileName).yafupload` | `u(UserID)-(AttachmentID).(FileName).yafupload` |

## MySQL and MariaDB

* A new forum stores attachments and avatars in the database in columns of the type `blob`, which only allow 64 KB. If the old forum has larger files **in the database**, the converter stops with a message. The destination already contains the new, empty forum then: enlarge its columns, and start the conversion again.

  ```sql
  ALTER TABLE yaf_Attachment MODIFY FileData longblob;
  ALTER TABLE yaf_User MODIFY AvatarImage longblob;
  ```

  This is not needed with **Create new tables** or a script, they allow 4 GB.
* Dates are stored without fractions of a second.
* Triggers in the destination have to be removed during the conversion.

## Convert other databases

The converter also works with databases that are not a YAF.NET forum. Select **Create new tables (in an empty database)**, or a backup file as destination, and choose the tables to convert. They are created with their keys, indexes, foreign keys and default values. On a server the database must already exist; for SQLite the file is created.

Views (except those of YAF.NET), triggers, check constraints, functions and stored procedures are **not** converted. The converter lists everything that was left out.

Some differences between the databases remain:

* SQLite has no exact decimal numbers: numbers with more than about 15 digits are rounded.
* PostgreSQL and MySQL store 6 digits of a second, SQL Server 7.
* PostgreSQL doesn't store the original offset of dates with a time zone; the moment is the same.
* PostgreSQL distinguishes upper and lower case when it compares texts, the others usually don't.

## Troubleshooting

| Message or problem | Solution |
|--------------------|----------|
| *The source forum has the database version ..., but the new one would have ...* | The old forum is not on 4.2.0. [Update it](Upgrade-YAF.NET-v4.x.x), or use a backup file as source so that the converter can [upgrade a copy](#upgrade-an-old-forum). |
| *The forums have different database versions* | The destination already contains a forum with another version. Update both to the same version, or use an empty database. |
| *The destination has none of the tables of the source* | The destination is not empty, and the table prefix (`DatabaseObjectQualifier`) of its forum is different. Use the same prefix or an empty database. |
| The certificate of the SQL Server is rejected | Select **Trust server certificate (for self-signed certificates)** in the dialog of **Create...**, or add `TrustServerCertificate=True` to the connection string. |
| The new website shows the installation wizard | The website found no forum in its database. Don't continue with the wizard, but check:<br>- Was the conversion finished? After an error or **Cancel** the destination can contain a new forum without any data. Start the conversion again.<br>- Is it the right database, and the same `DatabaseObjectQualifier` as before? With SQLite, a wrong path creates a new, empty file. |
| The new website shows an error page | The website can't connect to the database, or the database belongs to a newer version of YAF.NET. The page shows the reason. Check the connection string and `ConnectionProviderName`, see also [Troubleshooting](Troubleshooting). |

The details of an error are in the log files:

* Windows: `%LocalAppData%\YAFNET.DbConverter\logs`
* Linux: `~/.local/share/YAFNET.DbConverter/logs`

Connection strings are not logged, but the error messages of the databases can contain names of servers and users, or values of a row. Check the file before you attach it to a public [issue](https://github.com/YAFNET/YAFNET.DbConverter/issues).

## See also

* [Database backup](Database-Backup)
* [Installation of YAF.NET v4](Installation-YAF.NET-v4.x.x)
* [Upgrade from v3 to v4](Upgrade-to-YAF-v4)
* [BoardConfiguration Settings](BoardConfiguration-Settings)
