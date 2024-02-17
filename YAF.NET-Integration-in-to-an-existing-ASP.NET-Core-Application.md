If you want to integrate YAF.NET in to an existing .NET (Core) 8 Application there is an Sample Application available 

https://github.com/YAFNET/YAF.SampleWebApplication/releases

This Application is a Standard Visual Studio Sample ASP.NET Core Application, including YAF.NET integrated Area

If you want to manually integrate YAF.NET here is an very quick Guide on how to do it...

# Quick Guide

## Add the YAF Nuget Packages
1. Install the [YAFNET.Core](https://www.nuget.org/packages/YAFNET.Core/) Package via Nuget Browser or the console

``` cmd
> dotnet add package YAFNET.Core
```

2. Install the [YAFNET.Web](https://www.nuget.org/packages/YAFNET.Web/) Package via Nuget Browser or the console

``` cmd
> dotnet add package YAFNET.Web
```

3. Depending on which Data Provider you want top use add the package ..

[**YAFNET.Data.SqlServer**](https://www.nuget.org/packages/YAFNET.Data.SqlServer/) Package via Nuget Browser or the console
``` cmd
> dotnet add package YAFNET.Data.SqlServer
```

[**YAF.Data.MySQL**](https://www.nuget.org/packages/YAFNET.Data.MySQL/) Package via Nuget Browser or the console
``` cmd
> dotnet add package YAFNET.Data.MySQL
```

[**YAFNET.Data.PostgreSQL**](https://www.nuget.org/packages/YAFNET.Data.PostgreSQL/) Package via Nuget Browser or the console
``` cmd
> dotnet add package YAFNET.Data.PostgreSQL
```

[**YAFNET.Data.Sqlite**](https://www.nuget.org/packages/YAFNET.Data.Sqlite/) Package via Nuget Browser or the console
``` cmd
> dotnet add package YAFNET.Data.Sqlite
```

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



1. Create subdirectory **/forum/** in the root of your application.

Into this directory copy all YAF.NET Files and folders, **EXCEPT**...
* App_Browsers
* bin
* and all the .config files

2. Copy the folders (above) into the root of your the application. 

3. Modify the .config files and copy them to the application root directory (see below)
* **web.config:** merge the 'recommended' web.config with your existing web.config. 
* **app.config:** Set the **YAF.FileRoot**, **YAF.AppRoot** and **YAF.BaseUrlMask**. The rest should be handled by the setup application when you browse the site the first time.

```xml
<add key="YAF.FileRoot" value="~/forum"/>
```
```xml
<add key="YAF.AppRoot" value="~/forum" />
```

4. If you want the forum in your own page (e.g., masterpage) then create a page with inside the forum directory:

```asp
<%@ Register TagPrefix="YAF" Namespace="YAF.Web.Controls" Assembly="YAF.Web" %>
```

at the top and:

```asp
<YAF:Forum runat="server" ID="forum" BoardID="1" />
```

where you want the forum to appear on your page. Otherwise, you can just use the existing default.aspx in the /forum/ directory.

5. Browse to the page you just created. e.g., http://www.yourwebsite.com/forum/forumtest.aspx or http://www.yourwebsite.com/forum/ and follow any prompts as it connects to your database and displays the forum.
