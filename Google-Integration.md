To Enable Google Single Sign On Integration in YAF.NET (3.00 or higher is required)...

* You need to Enable "Enable Single Sign On" in the Host Settings of your Forum. 
* And you need Google API Access for your website.

### Register your Website on Googlecom

1. Go to https://developers.google.com/identity/sign-in/web/sign-in
2. Next Click on "Configure a project"
3. In the Configure your OAuth client dialog, select Web server.
4. In the Authorized redirect URIs text entry box, set the redirect URI. For example, https://yourdomain.com/signin-google
_Replace "yourdomain.com" with your actual forum URL_
 
5. After your Application is created your Client ID/secret are created, which are needed for YAF.NET.
6. The Client ID/secret needs to be entered in the app.config in your Forum

`
<add key="YAF.GoogleClientID" value="XXXX" />
`

`
<add key="YAF.GoogleClientSecret" value="XXXX" />
`

When Everything is setup correctly a "Login with Google" Button should occur on the login page.

### Login for Users
* Users are able to Register/Login with Google