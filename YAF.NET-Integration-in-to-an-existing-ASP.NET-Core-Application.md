If you want to integrate YAF.NET in to an existing .NET (Core) 10 Application there is an Sample Application available 

https://github.com/YAFNET/YAF.SampleWebApplication/releases

This Application is a Standard Visual Studio Sample ASP.NET Core Application, including YAF.NET integrated Area

If you want to manually integrate YAF.NET here is an very quick Guide on how to do it...

# Quick Guide

## Add the YAF Nuget Packages
1. Install the [YAFNET.RazorPages](https://www.nuget.org/packages/YAFNET.RazorPages/) Package via Nuget Browser or the console

[![NuGet](https://img.shields.io/nuget/v/YAFNET.RazorPages.svg)](https://nuget.org/packages/YAFNET.RazorPages)

``` cmd
> dotnet add package YAFNET.RazorPages
```

> [!NOTE]  
> If you want to use the Pages Directly, without using the RazorPages Nuget Package. Then you would need to copy the Areas and wwwroot folder from the Razor Pages Source [https://github.com/YAFNET/YAFNET/tree/master/yafsrc/YAFNET.UI/YAFNET.RazorPages](https://github.com/YAFNET/YAFNET/tree/master/yafsrc/YAFNET.UI/YAFNET.RazorPages).
>
> And add the YAFNET.Web Nuget Package
> [![NuGet](https://img.shields.io/nuget/v/YAFNET.Web.svg)](https://nuget.org/packages/YAFNET.Web)
>
> ``` cmd
> > dotnet add package YAFNET.Web
> ```


2. Depending on which Data Provider you want top use add the package ..

[**YAFNET.Data.SqlServer**](https://www.nuget.org/packages/YAFNET.Data.SqlServer/) Package via Nuget Browser or the console

[![NuGet](https://img.shields.io/nuget/v/YAFNET.Data.SqlServer.svg)](https://nuget.org/packages/YAFNET.Data.SqlServer)

``` cmd
> dotnet add package YAFNET.Data.SqlServer
```

[**YAF.Data.MySQL**](https://www.nuget.org/packages/YAFNET.Data.MySQL/) Package via Nuget Browser or the console

[![NuGet](https://img.shields.io/nuget/v/YAFNET.Data.MySQL.svg)](https://nuget.org/packages/YAFNET.Data.MySQL)

``` cmd
> dotnet add package YAFNET.Data.MySQL
```

[**YAFNET.Data.PostgreSQL**](https://www.nuget.org/packages/YAFNET.Data.PostgreSQL/) Package via Nuget Browser or the console

[![NuGet](https://img.shields.io/nuget/v/YAFNET.Data.PostgreSQL.svg)](https://nuget.org/packages/YAFNET.Data.PostgreSQL)

``` cmd
> dotnet add package YAFNET.Data.PostgreSQL
```

[**YAFNET.Data.Sqlite**](https://www.nuget.org/packages/YAFNET.Data.Sqlite/) Package via Nuget Browser or the console

[![NuGet](https://img.shields.io/nuget/v/YAFNET.Data.Sqlite.svg)](https://nuget.org/packages/YAFNET.Data.Sqlite)

``` cmd
> dotnet add package YAFNET.Data.Sqlite
```

## Getting Started

### Program.cs

``` csharp
var builder = WebApplication.CreateBuilder(args);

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

builder.Services.AddYafCore(builder.Configuration);

// only needed for blazor
builder.Services.AddServerSideBlazor();

var app = builder.Build();

....

app.RegisterAutofac();

app.UseAntiXssMiddleware();

app.UseStaticFiles();

app.UseSession();

app.UseYafCore(BoardContext.Current.ServiceLocator, app.Environment);

app.UseRobotsTxt(app.Environment);

app.MapRazorPages();

// only needed for blazor
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");

app.MapAreaControllerRoute(
    name: "default",
    areaName: "Forums",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.MapControllers();

app.MapHub<NotificationHub>("/NotificationHub");
app.MapHub<ChatHub>("/ChatHub");

app.MapHub<AllChatHub>("/AllChatHub");

await app.RunAsync();

```


> [!NOTE]  
> Remove the `.AddYafRazorPages(app.Environment);` if you use the source version

### appSettings.json
1. The **DefaultConnection** section needs to be added for the server connection
2. The **MailConfiguration** section needs to be added for the mail server configuration
3. The **BoardConfiguration** section needs to be added for YAFNET Configuration

``` json
{
  "ConnectionStrings": {
   "DefaultConnection": "data source=WATCHER-ONE\\SQLEXPRESS;initial catalog=yafnet;Integrated Security=True;TrustServerCertificate=True;" 
  },
  ....
  "MailConfiguration": {
    "Mail": "",
    "Password": "",
    "Host": "localhost",
    "Port": 25
  },
  "BoardConfiguration": {
    "GDPRControllerAddress": "",
    "BoardID": 1,
    "CategoryID": 0,
    "ConnectionProviderName": "Microsoft.Data.SqlClient"
    "DatabaseObjectQualifier": "yaf_",
    "DatabaseOwner": "dbo",
    "BoardRoot": "",
    "MultiBoardFolders": false,
    "AllowLoginAndLogoff": true,
    "SqlCommandTimeout": 99999,
    "BannedIpRedirectUrl": "",
    "URLRewritingMode": "Unicode",
    "UseHttpsRedirection": true,
    "Area": "Forums",
    "StaticFilesRoot": "Forums/"
  },
  .....
}
```

Now the Forum is ready and you can add a link to your `_Layout.cshtml`

``` csharp
 <li class="nav-item">
     <a class="nav-link" asp-area="Forums" asp-page="/Index">Forums</a>
 </li>
```
