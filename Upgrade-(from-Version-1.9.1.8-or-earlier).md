# Upgrade from Version 1.9.1.8 (or earlier) to YAF.NET v2.30 (or newer)

### STEP 1. BACKUP

1.  **BACKUP YOUR DATABASE**
2. Backup all your existing installation YAF files

***

### STEP 2. REMOVE

1.  Remove the following directories from your forum root directory:

* _\bin_
* _\classes_
* _\controls_
* _\defs_
* _\editors_
* _\install_
* _\language_
* _\pages_
* _\template_
* _\themes_
* _\Web References_

2. Be careful not to delete the /images or /Uploads directory.
3.  **BACKUP YOUR DATABASE**

***

### STEP 3. UNZIP

1.  Unzip the file structure YAF-vX.X.X.X-Upgrade ZIP archive to the folder you want to run YAF to run inside. The YAF \Bin directory **must** be in your application root.

**WARNING:**  If you use a custom Forum Logo Image don't override the forumlogo.jpg in the root folder

***

### STEP 4. UPGRADE - The WEB.CONFIG FILE

Please follow these important directions:

1. You need to MERGE the v1.9.1.upgrade.web.config with your web.config file, or if you unsure rename the v1.9.1.upgrade.web.config to web.config and replace it in the application folder
2. Copy the the configs\db.config to the same folder as the web.config you need to modify the connection string in the db.config. Previously that connection string was set in the yafnet.config under..

```xml
<connstr>user id=xxx;pwd=xxx;data source=(local);initial catalog=yafnet;timeout=90</connstr>
```

that string needs to be entered in the db.config

```xml
<add name="yafnet" connectionString="user id=xxx;pwd=xxx;data source=(local);initial catalog=yafnet;timeout=90" providerName="System.Data.SqlClient"/>
```

3. Also Copy the configs\app.config and configs\mail.config to the same folder as the web.config.

4. Modify the SMTP settings by entering your mail server information In the mail.config.

**How to merging Web.Config Files:**

1.  A tip to merge web.config files is to download both of them, then use a merge program to combine. WinMerge is a free and excellent merge program which you can download here:
[http://www.winmerge.org/](http://www.winmerge.org/)

***

### STEP 5. UPGRADE Wizard:

1.  Open the file &lt;YAF.AppRoot>install/default.aspx on your web site. If you are testing on your local computer, under a directory called YetAnotherForum.Net, the address should be:
http://localhost/yetanotherforum.net/install/
2.  The wizard will guide you through the upgrade process.

_NOTE: The Install Wizard Password can be found in the app.config under_
 
```xml
<add key="YAF.ConfigPassword" value="pass" />
```