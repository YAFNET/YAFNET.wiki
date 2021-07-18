# Upgrade from Version 1.9.5.5 (or above) to YAF.NET v2.31x (or newer)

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

### STEP 4. Update the Web.config

Please follow these important directions:

1. You need to MERGE the recommended.web.config with your web.config file, or if you unsure rename the recommended.web.config to web.config and replace it in the application folder

Change the Line from....

```xml
<add name="UrlRewriter" type="Intelligencia.UrlRewriter.RewriterHttpModule,Intelligencia.UrlRewriter" />
```

to

```xml
<section name="rewriter"
             type="YAF.UrlRewriter.Configuration.RewriterConfigurationSectionHandler, YAF.UrlRewriter"
             requirePermission="false" />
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
<add namespace="YAF.Classes" />
```

to

```xml
<add namespace="YAF.Configuration" />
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

* * *

Remove line...
```xml
<add tagPrefix="YAF" namespace="YAF.Controls.Statistics" assembly="YAF.Controls"/>
```
* * *

Add, or update the node...
```xml
</system.web>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="Microsoft.Extensions.Primitives" publicKeyToken="ADB9793829DDAE60" culture="neutral"/>
        <bindingRedirect oldVersion="0.0.0.0-5.0.0.1" newVersion="5.0.0.1"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Runtime.CompilerServices.Unsafe" publicKeyToken="B03F5F7F11D50A3A" culture="neutral"/>
        <bindingRedirect oldVersion="0.0.0.0-5.0.0.0" newVersion="5.0.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Memory" publicKeyToken="CC7B13FFCD2DDD51" culture="neutral"/>
        <bindingRedirect oldVersion="0.0.0.0-4.0.1.1" newVersion="4.0.1.1"/>
      </dependentAssembly>
      <probing privatePath="bin;bin\languages"/>
      <dependentAssembly>
        <assemblyIdentity name="Newtonsoft.Json" publicKeyToken="30ad4fe6b2a6aeed"/>
        <bindingRedirect oldVersion="0.0.0.0-13.0.0.0" newVersion="13.0.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Microsoft.Bcl.AsyncInterfaces" publicKeyToken="cc7b13ffcd2ddd51"/>
        <bindingRedirect oldVersion="0.0.0.0-5.0.0.0" newVersion="5.0.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Microsoft.Owin" publicKeyToken="31bf3856ad364e35" culture="neutral"/>
        <bindingRedirect oldVersion="0.0.0.0-4.2.0.0" newVersion="4.2.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Microsoft.Owin.Security.OAuth" publicKeyToken="31bf3856ad364e35" culture="neutral"/>
        <bindingRedirect oldVersion="0.0.0.0-4.2.0.0" newVersion="4.2.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Microsoft.Owin.Security" publicKeyToken="31bf3856ad364e35" culture="neutral"/>
        <bindingRedirect oldVersion="0.0.0.0-4.2.0.0" newVersion="4.2.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Microsoft.Owin.Security.Cookies" publicKeyToken="31bf3856ad364e35" culture="neutral"/>
        <bindingRedirect oldVersion="0.0.0.0-4.2.0.0" newVersion="4.2.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Threading.Tasks.Extensions" publicKeyToken="cc7b13ffcd2ddd51"/>
        <bindingRedirect oldVersion="0.0.0.0-4.2.0.1" newVersion="4.2.0.1"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Web.Helpers" publicKeyToken="31bf3856ad364e35"/>
        <bindingRedirect oldVersion="1.0.0.0-3.0.0.0" newVersion="3.0.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Web.WebPages" publicKeyToken="31bf3856ad364e35"/>
        <bindingRedirect oldVersion="1.0.0.0-3.0.0.0" newVersion="3.0.0.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Web.Mvc" publicKeyToken="31bf3856ad364e35"/>
        <bindingRedirect oldVersion="1.0.0.0-5.2.7.0" newVersion="5.2.7.0"/>
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Memory" culture="neutral" publicKeyToken="cc7b13ffcd2ddd51"/>
        <bindingRedirect oldVersion="0.0.0.0-4.0.1.1" newVersion="4.0.1.1"/>
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
  <system.webServer>
```
* * *

Change the Line from....

```xml
 <probing privatePath="bin;" />
```

to

```xml
  <probing privatePath="bin;bin\languages" />
```

to

```xml
  <add name="YafTaskModule" type="YAF.Core.TaskModule, YAF.Core" />
```

* * *

Change the Line from....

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

* * *

**How to merging Web.Config Files:**

1.  A tip to merge web.config files is to download both of them, then use a merge program to combine. WinMerge is a free and excellent merge program which you can download here:
[http://www.winmerge.org/](http://www.winmerge.org/)

* * *

### STEP 5. UPGRADE Wizard

1.  Open the file /install/default.aspx on your web site. If you are testing on your local computer, under a directory called YetAnotherForum.Net, the address should be:
http://localhost/yetanotherforum.net/install/
2.  The wizard will guide you through the upgrade process.

_NOTE: The Install Wizard Password can be found in the app.config under_ 

```xml
<add key="YAF.ConfigPassword" value="pass" />
```