# web.config changes from v2.30.16 to v3.2.14

> [!NOTE]
> Only needed when you upgrade a YAF.NET **v2** forum to v3. To upgrade directly to v4, see [Upgrade from 1.x or 2.x to v4](Upgrade-from-YAF-v2-to-v4). The [migration tool](https://yetanotherforum.net/MigrationTool) makes these changes for you; this page lists them for manual changes. See [Upgrade an existing installation](Upgrade-an-Existing-YAF.NET-Installation).

Remove the node:

```xml
 <roleManager ....>
  <providers>
     ...
  </providers>
    </roleManager>
```

* * *

Remove the node:

```xml
 <profile ...>
    <providers>
    ...
    </providers>
 </profile>

```

* * *

## assemblyBinding section
Add the node:
```xml
</system.web>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <probing privatePath="bin" />
      <dependentAssembly>
 <assemblyIdentity name="System.Diagnostics.DiagnosticSource" publicKeyToken="CC7B13FFCD2DDD51" culture="neutral"/>
 <bindingRedirect oldVersion="0.0.0.0-11.0.0.0" newVersion="11.0.0.0"/>
</dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="Newtonsoft.Json" publicKeyToken="30ad4fe6b2a6aeed" />
     <bindingRedirect oldVersion="0.0.0.0-13.0.0.0" newVersion="13.0.0.0" />
   </dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="Microsoft.Bcl.AsyncInterfaces" publicKeyToken="cc7b13ffcd2ddd51"/>
     <bindingRedirect oldVersion="0.0.0.0-11.0.0.0" newVersion="11.0.0.0"/>
   </dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="Microsoft.Owin" publicKeyToken="31bf3856ad364e35" culture="neutral"/>
     <bindingRedirect oldVersion="0.0.0.0-4.2.3.0" newVersion="4.2.3.0"/>
   </dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="Microsoft.Owin.Security" publicKeyToken="31bf3856ad364e35" culture="neutral"/>
     <bindingRedirect oldVersion="0.0.0.0-4.2.3.0" newVersion="4.2.3.0"/>
   </dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="Microsoft.Extensions.Primitives" publicKeyToken="ADB9793829DDAE60" culture="neutral"/>
     <bindingRedirect oldVersion="0.0.0.0-11.0.0.0" newVersion="11.0.0.0"/>
   </dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="System.Runtime.CompilerServices.Unsafe" publicKeyToken="B03F5F7F11D50A3A" culture="neutral"/>
     <bindingRedirect oldVersion="0.0.0.0-6.0.3.0" newVersion="6.0.3.0"/>
   </dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="System.Threading.Tasks.Extensions" publicKeyToken="cc7b13ffcd2ddd51"/>
     <bindingRedirect oldVersion="0.0.0.0-4.2.4.0" newVersion="4.2.4.0"/>
   </dependentAssembly>
   <dependentAssembly>
     <assemblyIdentity name="System.Memory" culture="neutral" publicKeyToken="cc7b13ffcd2ddd51" />
     <bindingRedirect oldVersion="0.0.0.0-4.0.5.0" newVersion="4.0.5.0" />
   </dependentAssembly>
   <dependentAssembly xmlns="urn:schemas-microsoft-com:asm.v1">
    <assemblyIdentity name="System.Buffers" culture="neutral" publicKeyToken="CC7B13FFCD2DDD51" />
    <bindingRedirect oldVersion="0.0.0.0-4.0.5.0" newVersion="4.0.5.0"  />
   </dependentAssembly>
    </assemblyBinding>
  </runtime>
  <system.webServer>
```
* * *

Remove the line:

```xml
  <add name="TaskModule" type="YAF.Core.TaskModule, YAF.Core" />
```

* * *

Remove the line:

```xml
 <remove name="TaskModule" />
```

* * *

Remove the line:

```xml
 <add name="TaskModule" type="YAF.Core.TaskModule, YAF.Core" preCondition="managedHandler" />
```

Remove the line:

```xml
 <add namespace="YAF.Utils" />
```

Remove:

```xml
<authentication mode="Forms">
      <forms name=".YAFNET_Authentication" protection="All" timeout="43200" cookieless="UseCookies" />
    </authentication>
```

## IMPORTANT: Membership migration

The membership settings must be moved to the `appSettings` section in the `app.config`. Only add the values that are in **your** `web.config`: with wrong settings users can't log in with their old passwords. The standard `web.config` of 2.x has no `hashCase` and no `hashHex`, then leave these two keys out (the defaults are `None` and `false`).

The line:
```xml
<membership defaultProvider="YafMembershipProvider" hashAlgorithmType="SHA1">
```

becomes in the `app.config`:
```xml
<add key="YAF.LegacyMembershipHashAlgorithmType" value="SHA1" />
```

and

```xml
<add connectionStringName="yafnet" applicationName="YAF.NET" name="YafMembershipProvider"
             requiresUniqueEmail="true" hashCase="Upper" hashHex="true" type="YAF.Providers.Membership.YafMembershipProvider"
             enablePasswordReset="true" useSalt="true" requiresQuestionAndAnswer="false"
             />
```

becomes in the `app.config`:
```xml
  <add key="YAF.LegacyMembershipHashCase" value="Upper" />
  <add key="YAF.LegacyMembershipHashHex" value="true" />
```

After that, remove the entire `<membership>` node.

When you later upgrade to v4, these keys move to the `BoardConfiguration` section of the `appsettings.json`, see [Upgrade to YAF.NET v4](Upgrade-to-YAF-v4#legacy-membership-settings).

* * *