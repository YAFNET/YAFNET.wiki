# Upgrade to YAF.NET v3.1.0 (or newer)

### STEP 1. BACKUP

1.  **BACKUP YOUR DATABASE**
2. Backup all your existing installation YAF files

* * *

### STEP 2. REMOVE

1.  Remove the following directories from your forum root directory:

* _\bin_
* _\controls_
* _\Content_
* _\editors_
* _\install_
* _\languages_
* _\pages_
* _\resources_
* _\Scripts_
* _\themes_

**WARNING:** 

1. Be careful not to delete the /images or /Uploads directory.

* * *

### STEP 3. UNZIP

1.  Unzip the file structure YAF-vX.X.X-Upgrade ZIP archive to the folder you want to run YAF to run inside. The YAF \Bin directory **must** be in your application root.
* * *

### STEP 4. Update the Web.config

Migrate your web.config You Can do that with our Migration Tool...
[https://yetanotherforum.net/MigrationTool](https://yetanotherforum.net/MigrationTool)

[List Of Web.Config changes from 2.30.16 to 3.0.2](https://github.com/YAFNET/YAFNET/wiki/Web.Config-changes-from-2.30.16-to-3.0.2)

* * *

### STEP 5. UPGRADE Wizard

1.  Open the file /install/default.aspx on your web site. If you are testing on your local computer, under a directory called YetAnotherForum.Net, the address should be:
http://localhost/yetanotherforum.net/install/
2.  The wizard will guide you through the upgrade process.

_NOTE: The Install Wizard Password can be found in the app.config under_ 

```xml
<add key="YAF.ConfigPassword" value="XXXXX" />
```