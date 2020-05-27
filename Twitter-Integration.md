To Enable Twitter Single Sign On Integration in YAF.NET (3.00 or higher is required)...

* You need to Enable "Enable Single Sign On" in the Host Settings of your Forum. 
* And you need an Twitter Application for your website.

### Register your Website on Twitter.com
Everything you need to know can be found on the Twitter Developers Portal (Of Course you need an Twitter Account)

1. Navigate to [https://apps.twitter.com/](https://apps.twitter.com/) and sign in 
2. Select **Create an app**. Fill out the **App name**, **Application description** and public **Website URI** (this can be temporary until you register the domain name)
3. Check the box next to **Enable Sign in with Twitter**
4. Go to the **Permissions** tab, click the Edit button and check the box next to **Request email address from users**.
5. Enter your development URI with /signin-twitter appended into the Callback URLs field (for example: https://yourdomain.com/signin-twitter). The Twitter authentication scheme configured later in this sample will automatically handle requests at /signin-twitter route to implement the OAuth flow.
6. Fill out the rest of the form and select **Create**. New application details are displayed:
7. Store the ConsumerKey and ConsumerSecret in the app.config..
`
<add key="YAF.TwitterConsumerKey" value="XXXX" />
`

`
<add key="YAF.TwitterConsumerSecret" value="XXXX" />
`

When Everything is setup correctly a "Login with Twitter" Button should occur on the login page.

### Login for Users
* Users are able to Register/Login with Twitter