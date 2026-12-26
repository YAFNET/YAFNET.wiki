# Plugins: custom pages and menu links (4.2.0+)

A plugin is a Razor class library (dll) that the forum loads when it starts. It can add pages (Razor pages that inherit from `ForumPage`, with the layout, the breadcrumb and the access checks of the forum), links in the menus, controllers, event handlers and Autofac modules. Nothing in the forum has to be changed or rebuilt.

## Install a plugin

Put the build output of the plugin into its own folder in `Plugins` (next to `appsettings.json`, another folder can be set with `BoardConfiguration:PluginsFolder`) and restart the application:

```
Plugins/
  MyPlugin/
    MyPlugin.dll          # the plugin (it references YAF.Core)
    SomeDependency.dll    # its own dependencies, loaded from this folder
    wwwroot/css/my.css    # static files, served at /plugins/MyPlugin/css/my.css
```

Copies of the forum assemblies (YAF.Core.dll, YAF.Types.dll...) in the folder are ignored, the forum uses its own.

## Write a plugin

**The project** (`MyPlugin.csproj`):

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>  <!-- the target framework of the forum -->
    <AddRazorSupportForMvc>true</AddRazorSupportForMvc>
    <StaticWebAssetsEnabled>false</StaticWebAssetsEnabled>
  </PropertyGroup>
  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
    <!-- the version of the forum; the forum assemblies are not copied with the plugin, the forum has them -->
    <PackageReference Include="YAFNET.Core" Version="4.2.0" />
    <PackageReference Include="YAFNET.Web" Version="4.2.0" />
    <Content Update="wwwroot\**" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
</Project>
```

**A page** (`Pages/Downloads.cshtml` and `Pages/Downloads.cshtml.cs`, with a `Pages/_ViewImports.cshtml` that adds `@addTagHelper YAF.Web.TagHelpers.*, YAF.Web`):

```cshtml
@page
@model DownloadsModel

<h2 class="h4">@Html.Icon("download")Downloads</h2>
```

```csharp
public class DownloadsModel : ForumPage
{
    public DownloadsModel()
    {
        this.PageTitle = "Downloads";
        // this.IsRegisteredPage = true;  members only
        // this.IsAdminPage = true;       host admins only
    }

    public override void CreatePageLinks() => this.PageBoardContext.PageLinks.AddLink("Downloads");

    public IActionResult OnGet() => this.Page();
}
```

The page is at `/Downloads`. `base("PAGE")` uses the texts of a page of the language files (its `TITLE` is the page title).

## Menu links

Every class of a plugin that implements `IForumMenuItemProvider` is asked on each page, it decides who sees a link:

```csharp
public class MenuItems : IForumMenuItemProvider
{
    public IEnumerable<ForumMenuItem> GetMenuItems(BoardContext context)
    {
        yield return new ForumMenuItem { Menu = ForumMenu.Main, Text = "Downloads", Page = "/Downloads", Icon = "download" };

        if (!context.IsGuest)
        {
            yield return new ForumMenuItem { Menu = ForumMenu.User, Text = "My downloads", Page = "/Downloads", Icon = "download" };
        }
    }
}
```

`ForumMenu.Main` is the main menu, `ForumMenu.User` the user menu (members) and `ForumMenu.Host` the host menu (host admins). A link has a `Page` (in the area of the forum) or a `Url`; the icons are the Font Awesome icons of the forum (a subset). When the forum runs in an area of another application (YAFNET.RazorPages), the pages of a plugin are in `Areas/Forums/Pages`.

## See also

- [BoardConfiguration Settings](BoardConfiguration-Settings) - `PluginsFolder`
- [Integration into an existing ASP.NET Core application](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application)
- [BB code extensions](BBCode-Extensions) - a BB code with a module in a plugin
- [Themes](Customization)
