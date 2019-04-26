### STEP 1. BACKUP

1.  **BACKUP YOUR DATABASE**
2. Backup all your existing installation YAF files

### STEP 2. REMOVE

1.  Remove the following directories from your forum root directory:

* _\bin_
* _\controls_
* _\editors_
* _\install_
* _\languages_
* _\pages_
* _\resources_

**WARNING:** 

1. Be careful not to delete the /images or /Uploads directory.
2. If you use a custom Forum Logo Image don't delete the forumlogo.jpg in the root folder



### STEP 3. UNZIP

1.  Unzip the file structure YAF-vX.X.X.X-Upgrade ZIP archive to the folder you want to run YAF to run inside. The YAF \Bin directory **must** be in your application root.

**WARNING:**  If you use a custom Forum Logo Image don't override the forumlogo.jpg in the root folder

### STEP 4. UPGRADE Wizard

1.  Open the file &lt;YAF.AppRoot>install/default.aspx on your web site. If you are testing on your local computer, under a directory called YetAnotherForum.Net, the address should be:
http://localhost/yetanotherforum.net/install/
2.  The wizard will guide you through the upgrade process.

_NOTE: The Install Wizard Password can be found in the app.config under_ 
`<add key="YAF.ConfigPassword" value="pass" />`