# YAF.NET in Umbraco

The package [YAFNET.Umbraco.Forums](https://www.nuget.org/packages/YAFNET.Umbraco.Forums) runs YAF.NET inside an [Umbraco](https://umbraco.com) site at `/Forums`, with **single sign-on through Umbraco Members**: a member logs in once on the site and is logged in to the forum.

The source, a sample site and more details are in the [YAF.Umbraco.Plugins.Forums](https://github.com/YAFNET/YAF.Umbraco.Plugins.Forums) repository.

## Features

* **Single sign-on:** the Umbraco member login is the forum login. A member is the forum user with the same user name. Logging out of the forum logs out of the site.
* **Automatic forum accounts:** the forum user is created the first time a member opens the forum.
* **Accounts managed by Umbraco:** the forum's login, register and password pages redirect to your Umbraco member pages. The forum's own account features (login box, password change, two-factor authentication, email change, account deletion, user creation/import) are hidden.
* **Isolated from Umbraco:** the forum middlewares only run for forum requests, never for Umbraco content, backoffice or API requests. No changes to `UseUmbraco()` are needed.
* **Backoffice dashboard:** a "Forums" dashboard in the Content section links to the forum and its administration.
* Works with SQL Server, SQLite, MySQL and PostgreSQL; the forum tables can be in the Umbraco database.

## Requirements

| | Version |
|---|---|
| Umbraco | 18 (.NET 10) |
| YAF.NET | 4.1.1 or later: the version of the plugin is the YAF.NET version it is built for |

## Installation

1. Add the plugin and the YAF.NET data provider for your database (see [SQLite: two packages](Installation-YAF.NET-v4.x.x#sqlite-two-packages) for SQLite):

   ```cmd
   dotnet add package YAFNET.Umbraco.Forums
   dotnet add package YAFNET.Data.SqlServer
   ```

2. In `Program.cs`, add one line before `builder.Build()`:

   ```csharp
   builder.CreateUmbracoBuilder()
       .AddBackOffice()
       .AddWebsite()
       .AddComposers()
       .Build();

   // YAF.NET under /Forums (switches the service provider to Autofac)
   builder.AddYafForums();

   WebApplication app = builder.Build();
   ```

   YAF.NET needs **Autofac** as the service provider, `AddYafForums()` sets it up for the whole site.

3. Add the forum settings to the `appsettings.json`:

   ```jsonc
   "ConnectionStrings": {
     // the forum database, can be the Umbraco database
     "DefaultConnection": "Server=...;Database=...;"
   },
   "YafForums": {
     "LoginUrl": "/login",          // the Umbraco member login page, empty = built-in page /forums-login
     "RegisterUrl": "/register",    // empty = LoginUrl
     "ForgotPasswordUrl": "",       // empty = LoginUrl
     "AutoProvisionMembers": true,
     "EnableBuiltInLoginPage": true
   },
   "BoardConfiguration": {
     "BoardID": 1,
     "ConnectionProviderName": "Microsoft.Data.SqlClient",
     "DatabaseObjectQualifier": "yaf_",   // the prefix of the forum tables, so they can be in the Umbraco database
     "DatabaseOwner": "dbo"
   },
   "MailConfiguration": { "Host": "localhost", "Port": 25 },
   "VapidConfiguration": { "PublicKey": "", "PrivateKey": "" }
   ```

   `ConnectionProviderName` must match the data provider package, see [BoardConfiguration Settings](BoardConfiguration-Settings#database). The plugin always sets `BoardConfiguration:Area` to `Forums` and `BoardConfiguration:HostManagesAccounts` to `true`.

4. Open `/Forums` and run the installation wizard. **The admin you create there becomes the forum admin when an Umbraco member with the same user name logs in**, so create that member in the backoffice.

5. Link the forum from your site: `<a href="/Forums">Forum</a>`.

### Login pages

If `YafForums:LoginUrl` is empty, `/forums-login` is a minimal member login page, so the forum works right away. For a real site, set `LoginUrl` (and `RegisterUrl`) to your Umbraco member pages. They must redirect to the `returnUrl` query parameter after the login. Set `EnableBuiltInLoginPage` to `false` to turn the built-in page off.

## How it works

The plugin uses the hooks YAF.NET has for applications that manage the accounts and have their own pipeline (see [Your application manages the accounts](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application#your-application-manages-the-accounts-410)):

* `HostManagesAccounts`: the forum links to the member login and hides its own account features. It doesn't register its service worker and web manifest, so they don't take over the Umbraco site; the push notifications still work.
* `AddYafCore(..., useHostIdentity: true)`: the forum adds no cookie of its own, the Umbraco member cookie is the login.
* `UseYafCoreForArea`: the forum middlewares only run for the forum requests, Umbraco keeps its own pipeline and its request cultures.

## Known limitations

* The static files of the forum are served from the site root (`/css`, `/js`, `/assets`, `/languages`, ...), and its API controllers use root routes (`/api/...`, `/Posts`, `/Poll`, ...). Don't use files or routes with the same names in your site.
* Changing the **user name** of a member creates a new forum user.
* The password rules are the ones of Umbraco Members, the password settings of the forum are not used.
* The forum pages use the forum layout. To use the header and footer of your site, override `Areas/Forums/Pages/Shared/_Layout.cshtml` in your site.
* The language switcher of the forum lists the request cultures of the site, not the forum languages.
