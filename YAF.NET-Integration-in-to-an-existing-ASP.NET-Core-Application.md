If you want to integrate YAF.NET in to an existing .NET (Core) 8 Application there is an Sample Application available 

https://github.com/YAFNET/YAF.SampleWebApplication/releases

This Application is a Standard Visual Studio Sample ASP.NET Core Application, including YAF.NET integrated Area

If you want to manually integrate YAF.NET here is an very quick Guide on how to do it...

# Quick Guide

## Add the YAF Nuget Packages
1. Install the [YAFNET.Core](https://www.nuget.org/packages/YAFNET.Core/) Package via Nuget Browser or the console

[![NuGet](https://img.shields.io/nuget/v/YAFNET.Core.svg)](https://nuget.org/packages/YAFNET.Core)

``` cmd
> dotnet add package YAFNET.Core
```

2. Install the [YAFNET.Web](https://www.nuget.org/packages/YAFNET.Web/) Package via Nuget Browser or the console

[![NuGet](https://img.shields.io/nuget/v/YAFNET.Web.svg)](https://nuget.org/packages/YAFNET.Web)

``` cmd
> dotnet add package YAFNET.Web
```

3. Depending on which Data Provider you want top use add the package ..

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

You also need the following packages

* Microsoft.AspNetCore.Identity.UI
* Microsoft.AspNetCore.Authentication.Facebook
* Microsoft.AspNetCore.Authentication.Google

## Getting Started

### Program.cs
In the `Program.cs` add `UseAutofacServiceProviderFactory`, `ConfigureYafAppConfiguration` and `ConfigureYafLogging` to the `IHostBuilder`.

``` csharp
 var host = Host.CreateDefaultBuilder(args).UseAutofacServiceProviderFactory()
     .ConfigureYafAppConfiguration().ConfigureYafLogging()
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
    });

    services.AddControllers();

    services.AddSignalR();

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
        endpoints.MapControllerRoute(
            name: "default",
            pattern: "{controller=Home}/{action=Index}/{id?}");
        endpoints.MapControllers();

        endpoints.MapYafHubs();
    });
    ...
}
```

## Import Pages and Static Files (css, images, js files)
To automatically download and import all pages and static files you can use npm and grunt. 

1. By Downloading and importing the GruntFile and package.json from... 

https://raw.githubusercontent.com/YAFNET/YAF.SampleWebApplication/master/YAF.SampleApp/Gruntfile.js
https://raw.githubusercontent.com/YAFNET/YAF.SampleWebApplication/master/YAF.SampleApp/package.json

2. Place it in the website root folder

3. Install the npm packages 

```cmd
> npm install
```

4. Runt the Grunt task `upgradeYAF` to import all YAF Razor Pages in the `Areas` Folder `Forums`, import the static files, and import the `GlobalUsings.cs`

```cmd
> grunt upgradeYAF
```

5. Compile CSS and JS Files

```cmd
> grunt
```

Now the Forum is ready and you can add a link to your `_Layout.cshtml`

``` csharp
 <li class="nav-item">
     <a class="nav-link" asp-area="Forums" asp-page="/Index">Forums</a>
 </li>
```
