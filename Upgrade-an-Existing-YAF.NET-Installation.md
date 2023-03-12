# Upgrade to YAF.NET v3.1.13 (or newer)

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

[List Of Web.Config changes from 2.30.16 to 3.1.11](https://github.com/YAFNET/YAFNET/wiki/Web.Config-changes-from-2.30.16-to-3.1.11)

* * *

### STEP 5. Auto UPGRADE

1.  When the Application runs after the files are copied to the server, then the Database will be updated automatically.
```