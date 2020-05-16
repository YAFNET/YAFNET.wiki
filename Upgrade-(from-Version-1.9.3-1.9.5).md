# Upgrade (from Version 1.9.3-1.9.5) to YAF.NET 2.31.x (or newer)

### STEP 1. BACKUP

1.  **BACKUP YOUR DATABASE**
2. Backup all your existing installation YAF files

* * *

### STEP 2. REMOVE

1.  Remove the following directories from your forum root directory:

* _\bin_
* _\controls_
* _\editors_
* _\install_
* _\languages_
* _\pages_
* _\resources_
* _\themes_

**WARNING:**
1. Be careful not to delete the /images or /Uploads directory.

* * *

### STEP 3. UNZIP

1.  Unzip the file structure YAF-vX.X.X.X-Upgrade ZIP archive to the folder you want to run YAF to run inside. The YAF \Bin directory **must** be in your application root.

* * *

### STEP 4. UPGRADE - The WEB.CONFIG FILE

Please follow these important directions:

You need to MERGE the changes from the configs\recommended-web.config with your web.config.

**How to merging Web.Config Files:**

1.  A tip to merge web.config files is to download both of them, then use a merge program to combine. WinMerge is a free and excellent merge program which you can download here:
[http://www.winmerge.org/](http://www.winmerge.org/)

* * *

**IMPORTANT**: Remove the following lines
```xml
<add tagPrefix="DotNetAge" namespace="DNA.UI.JQuery" assembly="DNA.UI.JQuery"/>
```
* * *
```xml
<add tagPrefix="DotNetAge" namespace="DNA.UI" assembly="DNA"/>``
```
* * *
```xml
<add tagPrefix="YAF" namespace="YAF.Classes.UI" assembly="YAF.Classes.UI"/>
```
* * *
```xml
<add tagPrefix="YAF" namespace="YAF.Classes.Utils" assembly="YAF.Classes.Utils"/>
```
* * *
```xml
<add tagPrefix="YAF" namespace="YAF.Classes.Core" assembly="YAF.Classes.Core"/>
```
* * *
```xml
<add tagPrefix="YAF" namespace="YAF.Classes.Data" assembly="YAF.Classes.Data"/>
```
* * *
```xml
<add namespace="YAF"/>
```
* * *
```xml
<add namespace="YAF.Classes.Utils"/>
```
* * *
```xml
<add namespace="YAF.Classes.Core"/>
```
```xml
<add namespace="YAF.Controls"/>
```
```xml
<add namespace="YAF.Classes.Data"/>
```
* * *
```xml
<add namespace="YAF.Classes.UI"/>
```

**IMPORTANT**: Update this following lines 

Change the Line from....

```xml
<add name="YafTaskModule" type="YAF.Classes.Core.YafTaskModule, YAF.Classes.Core"/>
```

to

```xml
<add name="YafTaskModule" type="YAF.Core.TaskModule, YAF.Core"/>
```

* * *

Change the Line from....

```xml
<add name="YafTaskModule" type="YAF.Classes.Core.YafTaskModule, YAF.Classes.Core" preCondition="managedHandler"/>
```

to

```xml
<add name="YafTaskModule" type="YAF.Core.TaskModule, YAF.Core" preCondition="managedHandler"/>
```

* * *

Change the Line from....

```xml
<profile enabled="true" defaultProvider="YafProfileProvider" inherits="YAF.Classes.Utils.YafUserProfile">
```

to

```xml
<profile enabled="true" defaultProvider="YafProfileProvider" inherits="YAF.Utils.YafUserProfile"/>
```
* * *

Change the Line from....

```xml
<add verb="POST,GET,HEAD" path="ajaxpro/*.ashx" type="AjaxPro.AjaxHandlerFactory, AjaxPro.2"/>
```

to

```xml
<add verb="GET" path="Resource.ashx" type="YAF.Core.Handlers.ResourceHandler, YAF.Core" />
```
* * *

Change the Line from....

```xml
<add name="AjaxPro" preCondition="integratedMode" verb="POST,GET,HEAD" path="ajaxpro/*.ashx" type="AjaxPro.AjaxHandlerFactory, AjaxPro.2" />
```

to

```xml
<add name="YafHandler" preCondition="integratedMode" verb="GET" path="Resource.ashx" type="YAF.Core.Handlers.ResourceHandler, YAF.Core" />
```

* * *

* * *

Change the Line from....

```xml
<add name="UrlRewriter" type="Intelligencia.UrlRewriter.RewriterHttpModule,Intelligencia.UrlRewriter" />
```

to

```xml
<add name="UrlRewriter" type="YAF.UrlRewriter.RewriterHttpModule,YAF.UrlRewriter" />
```

* * *

Change the Line from....

```xml
<add name="YafHandler" preCondition="integratedMode" verb="GET" path="Resource.ashx"
           type="YAF.YafResourceHandler, YAF" />
```

to

```xml
<add name="YafHandler" preCondition="integratedMode" verb="GET" path="Resource.ashx"
           type="YAF.Core.Handlers.ResourceHandler, YAF.Core" />
```

* * *

Change the Line from....

```xml
<add verb="GET" path="Resource.ashx" type="YAF.YafResourceHandler, YAF" />
```

to

```xml
<add verb="GET" path="Resource.ashx" type="YAF.Core.Handlers.ResourceHandler, YAF.Core" />
```

* * *

Change the Line from....

```xml
<add namespace="YAF.Controls" />
```

to

```xml
<add namespace="YAF.Web.Controls" />
```

* * *

Change the Line from....

```xml
 <add tagPrefix="YAF" namespace="YAF.Controls" assembly="YAF.Controls" />
```

to

```xml
 <add tagPrefix="YAF" namespace="YAF.Web.Controls" assembly="YAF.Web" />
```

***

Change the Line from....

```xml
 <probing privatePath="bin;" />
```

to

```xml
  <probing privatePath="bin;bin\languages" />
```

* * *
```xml
 <handlers>
            <add name="YafHandler" preCondition="integratedMode" verb="GET" path="Resource.ashx" type="YAF.Core.Handlers.YafResourceHandler, YAF.Core" />
          <add name="YafHandler" preCondition="integratedMode"
               verb="GET"
               path="Resource.ashx"
               type="YAF.Core.Handlers.ResourceHandler, YAF.Core" />
        </handlers>
```

to

```xml
  <handlers>
            <add name="YafHandler" preCondition="integratedMode" verb="GET" path="Resource.ashx" type="YAF.Core.Handlers.YafResourceHandler, YAF.Core" />
          <add name="YafHandler" preCondition="integratedMode"
               verb="GET"
               path="Resource.ashx"
               type="YAF.Core.Handlers.ResourceHandler, YAF.Core" />
          <add name="YafSitemapHandler"
               path="Sitemap.xml" verb="*"
               type="YAF.Core.Handlers.SiteMapHandler, YAF.Core"
               preCondition="integratedMode" />
          <add name="FileUploader"
               path="FileUploader.ashx"
               verb="*"
               type="YAF.Core.Handlers.FileUploader, YAF.Core"
               preCondition="integratedMode" />
        </handlers>
```

Change the Line from....

```xml
<add name="YafTaskModule" type="YAF.Core.YafTaskModule, YAF.Core" />
```

to

```xml
  <add name="YafTaskModule" type="YAF.Core.TaskModule, YAF.Core" />
```

* * *

### STEP 5. UPGRADE Wizard:

1.  Open the file &lt;YAF.AppRoot>install/default.aspx on your web site. If you are testing on your local computer, under a directory called YetAnotherForum.Net, the address should be:
http://localhost/yetanotherforum.net/install/
2.  The wizard will guide you through the upgrade process.

_NOTE: The Install Wizard Password can be found in the app.config under_ 

```xml
<add key="YAF.ConfigPassword" value="pass" />
```