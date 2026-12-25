# Integrate YAF.NET v4 into an existing ASP.NET Core application

This page shows how to add the forum to an existing ASP.NET Core (.NET 10 or .NET 11) application. The forum runs inside its own [Razor Pages area](https://learn.microsoft.com/aspnet/core/mvc/controllers/areas) (`Forums` in the examples below), next to your own pages.

> [!TIP]
> A complete working example is available as the [YAF.NET Sample Application](https://github.com/YAFNET/YAF.SampleWebApplication/releases). It is a standard Visual Studio ASP.NET Core application with YAF.NET integrated as an area. Start from there if you are not sure about a step.

## STEP 1. Add the NuGet packages

1. Install the [YAFNET.RazorPages](https://www.nuget.org/packages/YAFNET.RazorPages/) package. It contains the forum pages and static files.

   [![NuGet](https://img.shields.io/nuget/v/YAFNET.RazorPages.svg)](https://nuget.org/packages/YAFNET.RazorPages)

   ```cmd
   dotnet add package YAFNET.RazorPages
   ```

2. Install **one** data provider package for the database you want to use:

   | Database             | Package                                                                             |
   |----------------------|-------------------------------------------------------------------------------------|
   | Microsoft SQL Server | [YAFNET.Data.SqlServer](https://www.nuget.org/packages/YAFNET.Data.SqlServer/)     |
   | MySQL / MariaDB      | [YAFNET.Data.MySQL](https://www.nuget.org/packages/YAFNET.Data.MySQL/)             |
   | PostgreSQL           | [YAFNET.Data.PostgreSQL](https://www.nuget.org/packages/YAFNET.Data.PostgreSQL/)   |
   | SQLite               | [YAFNET.Data.Sqlite](https://www.nuget.org/packages/YAFNET.Data.Sqlite/)           |
   | SQLite with Microsoft.Data.Sqlite (e.g. ARM64) | [YAFNET.Data.Sqlite.Data](https://www.nuget.org/packages/YAFNET.Data.Sqlite.Data/) |

   ```cmd
   dotnet add package YAFNET.Data.SqlServer
   ```

   `ConnectionProviderName` in the `appsettings.json` (step 3) must match the package, see [BoardConfiguration Settings](BoardConfiguration-Settings#database).

3. (Optional) Install [YAFNET.UI.Chat](https://www.nuget.org/packages/YAFNET.UI.Chat/) if you want the real-time chat room at `/Chat` (a Razor Page with a SignalR hub, Blazor is not needed). It only needs the `AllChatHub` line in `Program.cs` below.

> [!NOTE]
> If you want to customize the forum pages instead of using the `YAFNET.RazorPages` package, copy the `Areas` and `wwwroot` folders from the [Razor Pages source](https://github.com/YAFNET/YAFNET/tree/master/yafsrc/YAFNET.UI/YAFNET.RazorPages) into your project and add the [YAFNET.Web](https://www.nuget.org/packages/YAFNET.Web) package instead:
>
> ```cmd
> dotnet add package YAFNET.Web
> ```
>
> In that case remove the `.AddYafRazorPages(builder.Environment)` call from `Program.cs`.

## STEP 2. Program.cs

```csharp
using Autofac;
using Autofac.Extensions.DependencyInjection;

using YAF.Core.Context;
using YAF.Core.Extensions;
using YAF.RazorPages;

var builder = WebApplication.CreateBuilder(args);

// YAF.NET uses Autofac as dependency injection container
builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory());

builder.Host.ConfigureYafLogging();

builder.Host.ConfigureContainer<ContainerBuilder>(containerBuilder =>
{
    containerBuilder.RegisterYafModules();
});

builder.Services.AddRazorPages(options =>
{
    options.Conventions.AddAreaPageRoute("Forums", "/SiteMap", "/Sitemap.xml");
}).AddYafRazorPages(builder.Environment);

// the second parameter is a comma separated list of routes the service worker (PWA) pre-caches
builder.Services.AddYafCore(builder.Configuration, "/Forums");

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Forums/Error");
    app.UseHsts();
}

app.RegisterAutofac();

// adds static files, session, security headers, routing, authentication, ...
app.UseYafCore(BoardContext.Current.ServiceLocator);

app.UseRobotsTxt(app.Environment);

app.MapRazorPages();

app.MapAreaControllerRoute(
    name: "default",
    areaName: "Forums",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.MapControllers();

// SignalR hubs for the real-time notifications
app.MapYafHubs();

// only needed for the chat (YAFNET.UI.Chat)
app.MapHub<YAF.UI.Chat.AllChatHub>("/AllChatHub");

await app.RunAsync();
```

> [!NOTE]
> `UseYafCore` already registers `UseStaticFiles`, `UseSession`, the anti-XSS middleware, `UseRouting`, `UseAuthentication` and `UseAuthorization`. Don't add them a second time.

> [!TIP]
> `AddYafCore` registers a health check of the forum database (`database`, since v4.2.3), it is part of the health checks of your application. If it has no address for them yet, add `app.UseHealthChecks("/health");` before `UseYafCore`.

## STEP 3. appsettings.json

Add the following sections to your `appsettings.json`:

1. `ConnectionStrings:DefaultConnection` - the connection string to the forum database
2. `MailConfiguration` - your SMTP server
3. `BoardConfiguration` - the forum settings. For an integration, `Area` and `StaticFilesRoot` must match the name of the area.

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
  "BoardConfiguration": {
    "GDPRControllerAddress": "",
    "BoardID": 1,
    "CategoryID": 0,
    "ConnectionProviderName": "Microsoft.Data.SqlClient",
    "DatabaseObjectQualifier": "yaf_",
    "DatabaseOwner": "dbo",
    "MultiBoardFolders": false,
    "AllowLoginAndLogoff": true,
    "SqlCommandTimeout": 99999,
    "URLRewritingMode": "Unicode",
    "UseHttpsRedirection": true,
    "Area": "Forums",
    "StaticFilesRoot": "Forums/"
  }
}
```

A description of all settings can be found on the [BoardConfiguration Settings](BoardConfiguration-Settings) page.

## STEP 4. Link to the forum

Add a link to the forum to your `_Layout.cshtml`:

```html
<li class="nav-item">
    <a class="nav-link" asp-area="Forums" asp-page="/Index">Forums</a>
</li>
```

When you open the forum for the first time, you are redirected to the installation wizard (`/Forums/Install/Install`), which creates the database tables and the admin account.

## Your application manages the accounts (4.1.0+)

By default the forum has its own login, registration and account pages. If your application has its own, the forum can use them. This is how the [Umbraco integration](Umbraco-Integration) works.

To sign the users in with an identity provider (OpenID Connect, SAML2, Entra ID...), see [Single sign-on](Single-Sign-On).

### The forum uses the login of your application

Set `HostManagesAccounts` in the `BoardConfiguration` section:

```json
"BoardConfiguration": {
    "HostManagesAccounts": true
}
```

* The login and register links of the forum go to the `Account/Login` and `Account/Register` pages of the forum area, with the `ReturnUrl`. Redirect them to the pages of your application.
* The forum's login box, password recovery, password change, two-factor authentication, email change, account deletion, the admin password change and the user creation/import are hidden and blocked.
* The forum doesn't register its service worker and web manifest (the scope of the service worker would be your whole site). The push notifications still work.

### Your application sets up ASP.NET Core Identity

If your application sets up ASP.NET Core Identity itself, call `AddYafCore` with `useHostIdentity: true`. The forum then doesn't add the default identity, its identity options and its authentication cookie, only the identity services it needs.

```csharp
builder.Services.AddIdentity<AspNetUsers, AspNetRoles>()
    .AddUserStore<MyUserStore>()
    .AddRoleStore<MyRoleStore>();

builder.Services.AddYafCore(builder.Configuration, "/Forums", useHostIdentity: true);
```

* The identity options (password rules, lockout...) keep their defaults unless you set them; the password settings of the forum are not used.
* Add the `Identity.Application` cookie before `AddYafCore`, for example with `AddIdentity`: the forum refreshes and ends sign-ins with it.
* The accounts stay in the forum tables (`AspNetUsers`, `AspNetRoles`). To keep them in your own tables, register your own `IUserStore<AspNetUsers>` and `IRoleStore<AspNetRoles>`; they replace the stores of the forum.
* A signed in user is the forum user with the same user name.
* External logins (`SignInManager.ExternalLoginSignInAsync`, `UserManager.AddLoginAsync`) need the forum user store of YAF.NET 4.1.2 or later, see [Single sign-on](Single-Sign-On#troubleshooting).

### Your application has its own middleware pipeline

`UseYafCore` sets up the whole pipeline (static files, routing, authentication...). If your application has its own pipeline, e.g. a CMS, use `UseYafCoreForArea` instead. Call it after the routing, authentication and authorization of your application:

```csharp
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.RegisterAutofac();

app.UseYafCoreForArea(
    BoardContext.Current.ServiceLocator,
    configureForumRequests: forum =>
    {
        // optional: middlewares of your application for the forum requests,
        // e.g. one that creates the forum user of a signed in account
        forum.UseMiddleware<MyForumUserMiddleware>();
    });
```

* The forum middlewares (anti-XSS, security headers, session, install check, banned IPs, user agents and countries, the forum languages, output cache, rate limiter) only run for the **forum requests**: the pages below the area (`/Forums`) and the controllers, pages and hubs of the forum. All other requests of your application are not changed.
* The static files, the forwarded headers (`TrustedProxies` is not used) and the HTTPS redirection stay with your application.
* The forum languages are only used for the forum requests, the request localization of your application is kept.
* `configureForumRequests` adds middlewares of your application for the forum requests. They run after the install check, with the session, before the forum loads the user of the page.
* To decide yourself which requests belong to the forum, pass `isForumRequest`. The default is `YafRequestMatcher.IsYafRequest` with the area of the `BoardConfiguration`.
