# YAF.NET Documentation

**YetAnotherForum.NET** (YAF.NET) is an open source discussion forum for ASP.NET Core: [about YAF.NET](About-YAF.NET) and its [features](YAF.NET-Features).

This documentation is for **YAF.NET v4** (.NET 10 or .NET 11). Pages for older versions are in the [legacy section](#legacy-yafnet-v3-and-older) at the end.

## Getting started

Choose how you want to run the forum:

| Hosting | Guide |
|---------|-------|
| Docker (all platforms) | [Running YAF.NET with Docker](Docker) - the quickest way to start |
| Windows with IIS | [Installation of YAF.NET v4](Installation-YAF.NET-v4.x.x) |
| Linux with nginx | [Hosting on Linux with nginx](Hosting-on-Linux-with-nginx) |
| Inside your own ASP.NET Core application | [Integration into an existing ASP.NET Core application](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application) |
| Inside an Umbraco site | [YAF.NET in Umbraco](Umbraco-Integration) |
| With single sign-on (OpenID Connect, SAML2, Entra ID...) | [Single sign-on](Single-Sign-On) |

Updating an existing v4 forum to a newer v4 release? See [Upgrade YAF.NET v4 to a newer v4 version](Upgrade-YAF.NET-v4.x.x). Upgrading from YAF.NET 3.x? See [Upgrade from v3 to v4](Upgrade-to-YAF-v4). Upgrading from 1.x or 2.x? See [Upgrade from 1.x or 2.x to v4](Upgrade-from-YAF-v2-to-v4).

## Configuration
* [BoardConfiguration Settings (appsettings.json)](BoardConfiguration-Settings)
* [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare)
* [Push notifications](Push-Notifications)

## Administration
The [Admin guide](Admin-Guide) explains the admin area of the forum, with the first steps after the installation:

* [Forums and categories](Admin-Forums-and-Categories) - the structure of the forum, forum settings and moderators
* [Users, roles and permissions](Admin-Users-Roles-and-Permissions) - roles, access masks, users, ranks and medals
* [Board settings](Admin-Board-Settings) and [host settings](Admin-Host-Settings)
* [Content](Admin-Content) - BB codes, replace words, tags and attachments
* [Mail and notifications](Admin-Mail-and-Notifications) - the emails of the forum, mass mail and digest
* [Maintenance](Admin-Maintenance) - prune, recycle bin, event log and database tools
* [Boards, languages and admin page access](Admin-Boards-Languages-and-Page-Access)
* [Moderator guide](Moderator-Guide) - the moderation queue, merge and split topics, warnings, the moderation log and appeals, canned replies and moderator notes

Tasks:
* [Set up a private forum (admin has to approve new users)](Setup-a-Private-Forum---Admin-has-to-approve-new-Users)
* [Protect YAF.NET against spam bots](Protect-YAF.NET-against-Spam-BOTS)
* [Database backup (nightly zipped backups to download)](Database-Backup)
* [Move a forum to another database (SQL Server, PostgreSQL, MySQL / MariaDB, SQLite)](Database-Converter)
* [Change the board logo](Change-Board-Logo)
* [Create a new theme or modify an existing one](Customization)

## Troubleshooting
* [Troubleshooting](Troubleshooting) - logs, IIS errors and common problems
* [Community support](Yet-Another-Forum-Community-Support)
* Like YAF.NET? [Support me on Ko-fi](https://ko-fi.com/w8tcha)

## Development
* [Build with the command line](Build-with-Command-Line)
* [Build with Visual Studio](Build-with-Visual-Studio)
* [Plugins](Plugins) - add your own pages and menu links without changing the forum
* [BB code extensions](BBCode-Extensions) - write your own BB codes, with or without a module

## Legacy: YAF.NET v3 and older

YAF.NET v3 (.NET Framework 4.8.1) is maintained in the [`netfx` branch](https://github.com/YAFNET/YAFNET/tree/netfx).

* [Installation of YAF.NET v3](Installation-YAF.NET-v3.x.x)
* [Upgrade an existing installation to v3.2.x](Upgrade-an-Existing-YAF.NET-Installation)
* [Integrate YAF.NET v3 into an existing ASP.NET application](YAF.NET-Integration-in-to-an-existing-ASP.NET-Application)
* [Build YAF.NET v3 with the command line](Build-with-Command-Line-(YAF-v3))
* [Migrate a v3 database from SQL Server to SQLite](Migrate-DB-from-MsSql-to-Sqlite)
* [web.config changes from v2.30.16 to v3.2.14](Web.Config-changes)
* [Upgrade from version 1.9.1.8 (or earlier) to v2.31.16](Upgrade-(from-Version-1.9.1.8-or-earlier))
