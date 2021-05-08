### Installation Requirements

Make sure your server / Host has the following requirements:

**Minimum Version Supported**
* Windows 2008 R2 Server (or above)
* IIS 7.0 (or above)
* ASP.NET .NET Framework 4.8
* SQL Server 2012 (or above)

### STEP 1. UNZIP

1.  The first step after downloading the Install Package, is to Unzip YAF.NET and copy the content to the physical location where the Application (YAF) will be run from. 

By default in IIS (Internet Information Server) expects the sites to be located at _c:\Inetpub\wwwroot\..._

***

### STEP 2. Configuring the Application in IIS (Internet Information Server)

1.  In IIS you need to create a new Virtual Directory, if you want to run YAF as application, that points to the physical directory where you extracted YAF in to.

2.  How to: [Create and Configure Virtual Directories in IIS](http://msdn.microsoft.com/en-us/library/bb763173.aspx)

3.  Make sure that the Application Pool for YAF is set to .NET 4

***

### STEP 3. SETUP DATABASE

1.  A valid database needs to exist on your SQL Server with proper permissions set so that YAF can access it. When you run YAF for the first time it will detect that the database is empty (or needs upgrading) and will automatically run you through the process
 required to create the SQL database structures needed.

***

### STEP 4. COPY WEB.CONFIG FILE

1.  You need to copy the file **recommended.web.config** to your yaf root Folder and rename it to
**web.config**. Warning: DO NOT edit the web.config unless you know what you're doing.

***

### STEP 4a. Generate a Machine Key for your installation.

1.  Open the file web.config and visit our Support Site to...

[Generate a Machine Key](http://yetanotherforum.net/key). 

Copy and paste the generated machine key to your web.config in the &lt;system.web&gt; section.

***

### STEP 4b. (OPTIONAL) MODIFY &quot;app.config&quot; FILE:

1.  By default YAF is designed to be installed at the root application on any IIS web server. If you want YAF to be installed off of the main root in a sub folder, you need to modify the root key. Make sure the files in the /bin directory of the YAF zip file
 are copied to /bin directory on the root of your web server. Then open up &quot;app.config&quot; and uncomment the **YAF.AppRoot** key. Enter the value as the&nbsp; directory to your forum. Example: If you have install the forum in the directory
 &quot;/forum/yaf/&quot; you will need to uncomment/add key with name **YAF.AppRoot** and value &quot;/forum/yaf/&quot; to app.config.

***

### STEP 4c. MODIFY &quot;mail.config&quot; FILE:

1.  Modify the SMTP settings by entering your mail server information. If you SMTP server requires SSL, you must add:

```xml
<add key="YAF.UseSMTPSSL" value="true" />
```

to your app.config or appSettings.

***

### STEP 5. Run The Install Wizard

1.  Open the file install/default.aspx on your web site. If you are testing on your local computer, under a directory called YetAnotherForum.Net, the address should be: http://localhost/yetanotherforum.net/install/

2.  The wizard will guide you through the Install Process.