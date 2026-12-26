# BB code extensions: write your own BB codes

The forum has two kinds of BB codes: the built-in ones (`[b]`, `[url]`, `[quote]`, `[note=info]`...) and the **BBCode Extensions**, which every board stores in its database. You can add your own extension in two ways:

| | Without a module | With a module |
|---|---|---|
| What you need | A search expression and the HTML, entered in the admin area | A C# class in a dll |
| Good for | Fixed HTML around the text: boxes, collapsible text, embedded players | Everything that needs code: dates, data of the forum, content that depends on the reader |
| Restart | No | Once, to load the dll |

Both are added in **Admin > Settings > BBCode Extensions > Add new BBCode**. All fields of that page are explained in [Content: BBCode Extensions](Admin-Content#edit-a-bb-code).

## Without a module

Example: `[faq=Question]Answer[/faq]` shows the question, a click opens the answer.

| Field | Value |
|---|---|
| **Name:** | `FAQ` |
| **Exec Order:** | `100` |
| **Description:** | `[FAQ=Question]Answer[/FAQ]` |
| **Use Toolbar:** | Off (the code is then in the **More BBCode** menu of the editor) |
| **Search RegEx:** | `\[faq=(?<question>[^\]]+)\](?<inner>.+?)\[/faq\]` |
| **Use Module:** | Off |
| **Replace RegEx:** | `<details class="card card-body mb-2"><summary>${question}</summary>${inner}</details>` |
| **Replace Variables:** | `question` |

`[faq=How do I start?]Read [b]the rules[/b] first.[/faq]` becomes:

```html
<details class="card card-body mb-2"><summary>How do I start?</summary>Read <strong>the rules</strong> first.</details>
```

How it works:

- `(?<inner>...)` is the text between the tags, `${inner}` inserts it. Other BB codes in it work.
- Every other group needs a name (`(?<question>...)`) and has to be listed in **Replace Variables:**, more than one separated by `;`.
- Use `.+?` (with the question mark) for the text, otherwise two codes in one post are read as one.
- The expression is not case-sensitive, and `.` also matches line breaks.
- The brackets `[` and `]` of the tags need a backslash.
- Values inside of an HTML tag (e.g. `<a href="${url}">`) are encoded by the forum, they can't leave the attribute. The forum does not check where a link goes: allow only what you expect, e.g. `(?<url>https://example\.com/[^\[\]\s]+)`.

## With a module

A module is a class that inherits from `YAF.Core.BBCode.BBCodeControl` and writes the HTML. The best place for it is a [plugin](Plugins) (4.2.0+), so nothing in the forum has to be changed or rebuilt.

Example: `[countdown=2027-01-01]New Year[/countdown]` shows the days until a date.

### 1. The project

`MyPlugin.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>  <!-- the target framework of the forum -->
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
    <!-- the version of the forum -->
    <PackageReference Include="YAFNET.Core" Version="4.2.3" />
  </ItemGroup>
</Project>
```

A plugin that also has pages needs the Razor SDK, see [Plugins](Plugins#write-a-plugin).

### 2. The class

`CountdownModule.cs`:

```csharp
using System.Globalization;
using System.Text;

using YAF.Core.BBCode;

namespace MyPlugin;

/// <summary>
/// [countdown=2027-01-01]New Year[/countdown]: the days until a date.
/// </summary>
public class CountdownModule : BBCodeControl
{
    public override Task RenderAsync(StringBuilder stringBuilder)
    {
        // the text between the tags, it is finished HTML
        var text = this.Parameters["inner"];

        if (!DateTime.TryParseExact(
                this.Parameters["date"], "yyyy-MM-dd", CultureInfo.InvariantCulture, DateTimeStyles.None, out var date))
        {
            // e.g. 2027-02-31: show only the text
            stringBuilder.Append(text);

            return Task.CompletedTask;
        }

        var days = Math.Max((date - DateTime.UtcNow.Date).Days, 0);
        var label = HtmlEncode(this.LocalizedString("COUNTDOWN_DAYS", "days"));

        stringBuilder.Append($"<span class=\"badge text-bg-info\">{days} {label}</span> {text}");

        return Task.CompletedTask;
    }
}
```

### 3. Install the plugin

Build the project and copy `MyPlugin.dll` into its own folder in `Plugins` (`Plugins/MyPlugin/MyPlugin.dll`, next to `appsettings.json`), then restart the application.

### 4. Add the BB code

| Field | Value |
|---|---|
| **Name:** | `COUNTDOWN` |
| **Exec Order:** | `100` |
| **Description:** | `[COUNTDOWN=2027-01-01]New Year[/COUNTDOWN]` |
| **Search RegEx:** | `\[countdown=(?<date>\d{4}-\d{2}-\d{2})\](?<inner>.+?)\[/countdown\]` |
| **Use Module:** | On |
| **Module Class Name:** | `MyPlugin.CountdownModule, MyPlugin` |
| **Replace Variables:** | `date` |

The module class name is the full class name with the namespace, a comma and the name of the assembly (the dll without `.dll`). A forum that is part of [your own application](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application) can have the class in the application itself, with the assembly name of the application.

### What a module can use

| Member | Description |
|---|---|
| `Parameters["inner"]` | The group `inner` of the search expression (empty without such a group). |
| `Parameters["name"]` | The other groups. Only those listed in **Replace Variables:** exist. |
| `MessageID` | The id of the post; `0` or `null` without a post, e.g. in a preview. |
| `DisplayUserID` | The id of the author of the post or signature. |
| `PageContext` | The current request: `PageContext.PageUserID`, `PageContext.IsGuest`, `PageContext.PageTopicID`... for the **reader**. |
| `this.Get<T>()` | A service of the forum, e.g. `ILinkBuilder`. |
| `this.GetRepository<T>()` | A table of the forum, e.g. `User` or `Topic`. |
| `LocalizedString("TAG", "default")` | The text `TAG` of the page `BBCODEMODULE` of the language files, or the default text. |
| `HtmlEncode(value)` | Encodes a value for HTML. |
| `GetUniqueId("prefix_")` | An id for an HTML element: a code can be more than once on a page. |

For example the number of posts of the author, for `[postcount]` with the search expression `\[postcount\]`:

```csharp
using System.Text;

using YAF.Core.BBCode;
using YAF.Core.Extensions;
using YAF.Types.Extensions;
using YAF.Types.Interfaces;
using YAF.Types.Models;

namespace MyPlugin;

public class PostCountModule : BBCodeControl
{
    public override async Task RenderAsync(StringBuilder stringBuilder)
    {
        var author = await this.GetRepository<User>().GetSingleAsync(u => u.ID == this.DisplayUserID);

        stringBuilder.Append(author?.NumPosts ?? 0);
    }
}
```

### Rules for the output

> [!WARNING]
> The forum writes the output of a module into the page as it is. A mistake here lets every member put scripts into their posts.

- `Parameters["inner"]` is finished HTML: the text is encoded and the other BB codes are converted. Write it as it is, but only **between** tags, never into an attribute.
- Never write a parameter into an attribute, a script or a style unless the search expression allows only harmless characters (like the `\d{4}-\d{2}-\d{2}` above).
- Encode everything that comes from somewhere else (user names, database values, translations) with `HtmlEncode`.
- Do not write the code itself into the output (e.g. `[countdown=2027-01-01]...[/countdown]` as a usage hint): the output is searched again, and the page never finishes.
- An error in a module is an error of the page: check the parameters, as the example does with the date.
- The module runs every time a post is shown, so keep database queries small.

More examples are the [modules of the forum](https://github.com/YAFNET/YAFNET/tree/master/yafsrc/YAFNET.Web/BBCodes), e.g. `SpoilerBBCodeModule` (collapsible text), `UserLinkBBCodeModule` (services and links) and `HideReplyModule` (content that depends on the reader).

## Copy a BB code to another board or forum

**Export Selected to XML** and **Import from XML** on the page **BBCode Extensions** copy the codes (see [Import and export](Admin-Content#import-and-export)). The file of the countdown:

```xml
<YafBBCodeList>
  <YafBBCode>
    <Name>COUNTDOWN</Name>
    <Description>[COUNTDOWN=2027-01-01]New Year[/COUNTDOWN]</Description>
    <OnClickJS />
    <DisplayJS />
    <EditJS />
    <DisplayCSS />
    <SearchRegex>\[countdown=(?&lt;date&gt;\d{4}-\d{2}-\d{2})\](?&lt;inner&gt;.+?)\[/countdown\]</SearchRegex>
    <ReplaceRegex />
    <Variables>date</Variables>
    <UseModule>true</UseModule>
    <UseToolbar>false</UseToolbar>
    <ModuleClass>MyPlugin.CountdownModule, MyPlugin</ModuleClass>
    <ExecOrder>100</ExecOrder>
  </YafBBCode>
</YafBBCodeList>
```

The dll of a module is not in the file, install the plugin on the other forum too.

## The code is shown as text

- The search expression does not match: test it with the text of the post, e.g. on [regex101.com](https://regex101.com) with the flavor .NET.
- The module was not found: **Admin > Event Log** has the entry "The module ... was not found". Check the class name, the assembly name, and that the dll is in the `Plugins` folder and the application was restarted.
- A built-in code has the same name (e.g. `[note=...]`): use another name.

## See also

- [Content: BBCode Extensions](Admin-Content#bbcode-extensions) - all fields, the default extensions, upgrades
- [Plugins](Plugins) - pages, menu links and the `Plugins` folder
