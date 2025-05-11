If you want to integrate YAF.NET in to an existing .NET (Core) 9 Application there is an Sample Application available 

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
In the `Program.cs` add `UseAutofacServiceProviderFactory` and `ConfigureYafLogging` to the `IHostBuilder`.

``` csharp
 var host = Host.CreateDefaultBuilder(args).UseAutofacServiceProviderFactory()
     .ConfigureYafLogging()
     .ConfigureWebHostDefaults(webHostBuilder => webHostBuilder.UseStartup<Startup>()).Build();

 return host.RunAsync();
```

### Startup.cs
You add the YAF.NET services and the YAF.NET UI in the Startup.cs of your application.

``` csharp
public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddRazorPages(options =>
    {
      options.Conventions.AddPageRoute("/SiteMap", "Sitemap.xml");
    }).AddYafRazorPages(this.Environment);

    services.AddYafCore(this.Configuration);
    ...
}

/// <summary>
/// Configures the container.
/// </summary>
/// <param name="builder">The builder.</param>
public void ConfigureContainer(ContainerBuilder builder)
{
    builder.RegisterYafModules();
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{

    app.RegisterAutofac();

    app.UseAntiXssMiddleware();

    app.UseStaticFiles();

    app.UseSession();

    app.UseYafCore(this.ServiceLocator, env);

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapRazorPages();
        endpoints.MapAreaControllerRoute(
            name: "default", 
            areaName:"Forums",
            pattern: "{controller=Home}/{action=Index}/{id?}");
        endpoints.MapControllers();

        endpoints.MapYafHubs();
    });
    ...
}
```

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
    "ConnectionProviderName": "Microsoft.Data.SqlClient", // <-- Use for SqlServer
    //"ConnectionProviderName": "Npgsql Data Provider", //<-- Use for PostgreSQL
    //"ConnectionProviderName": "System.Data.SQLite", // <-- Use for SQLite
    //"ConnectionProviderName": "MySql.Data.MySqlClient", // <-- Use for MySQL
    "DatabaseObjectQualifier": "yaf_",
    "DatabaseOwner": "dbo",
    "BoardRoot": "",
    "MultiBoardFolders": false,
    "AllowLoginAndLogoff": true,
    "SqlCommandTimeout": 99999,
    "BannedIpRedirectUrl": "",
    "URLRewritingMode": "Unicode",
    "UseHttpsRedirection": true,
    "Area": "Forums"
  },
  .....,
}
```

Now the Forum is ready and you can add a link to your `_Layout.cshtml`

``` csharp
 <li class="nav-item">
     <a class="nav-link" asp-area="Forums" asp-page="/Index">Forums</a>
 </li>
```
