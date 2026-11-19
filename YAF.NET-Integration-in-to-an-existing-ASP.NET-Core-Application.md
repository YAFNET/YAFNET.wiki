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

   ```cmd
   dotnet add package YAFNET.Data.SqlServer
   ```

3. (Optional) Install [YAFNET.UI.Chat](https://www.nuget.org/packages/YAFNET.UI.Chat/) if you want the real-time chat. The chat is a Blazor component, see the optional lines in `Program.cs` below.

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

// only needed for the chat (YAFNET.UI.Chat)
builder.Services.AddServerSideBlazor();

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
app.MapBlazorHub();
app.MapHub<YAF.UI.Chat.AllChatHub>("/AllChatHub");
app.MapFallbackToPage("/_Host");

await app.RunAsync();
```

> [!NOTE]
> `UseYafCore` already registers `UseStaticFiles`, `UseSession`, the anti-XSS middleware, `UseRouting`, `UseAuthentication` and `UseAuthorization`. Don't add them a second time.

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
