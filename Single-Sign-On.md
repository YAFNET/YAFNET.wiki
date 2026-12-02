# Single sign-on (OpenID Connect, SAML2, Entra ID...) (4.1.0+)

Your application can sign the users in with an identity provider (Keycloak, Entra ID, Auth0, Okta, Duende IdentityServer, a SAML2 IdP...) and the forum uses this login: a user who is signed in on your site is signed in to the forum, and the first login creates the forum account.

The forum doesn't talk to the provider itself. Your application does the login with ASP.NET Core Identity on the forum's user types, and the forum reads the Identity cookie. This page builds on [Your application manages the accounts](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application#your-application-manages-the-accounts-410).

A complete, working example is in the [sample application](https://github.com/YAFNET/YAF.SampleWebApplication): the folder `SingleSignOn` and the "Single sign-on" section of its Getting started page. Turn it on with `"OpenIdConnect": { "Enabled": true }` in `appsettings.json`; it is set up for the public [Duende demo server](https://demo.duendesoftware.com), so you can try it without your own provider.

## How it works

1. The forum runs with `HostManagesAccounts`: it has no login box, registration and password pages of its own. Its login and register links go to `/Forums/Account/Login?ReturnUrl=...` and `/Forums/Account/Register`.
2. Your application redirects these two pages to its sign-in page, which starts the login at the provider (a challenge).
3. The provider returns to the authentication handler, which signs in to the **external cookie** of Identity (`IdentityConstants.ExternalScheme`) and redirects to your callback page.
4. The callback finds the account of the provider login. At the first login it creates the account and the forum user (or links an existing account), then signs the user in with the **Identity cookie** (`IdentityConstants.ApplicationScheme`).
5. The forum reads the Identity cookie. A signed in user is the forum user with the same user name.

## STEP 1. Packages

Besides the YAF.NET packages (see [Integration](YAF.NET-Integration-in-to-an-existing-ASP.NET-Core-Application)), add the authentication handler of your provider, for OpenID Connect:

```cmd
dotnet add package Microsoft.AspNetCore.Authentication.OpenIdConnect
```

## STEP 2. appsettings.json

```json
"BoardConfiguration": {
    "HostManagesAccounts": true,
    ...
},
"OpenIdConnect": {
    "Authority": "https://login.example.com",
    "ClientId": "forum",
    "ClientSecret": ""
}
```

Keep the client secret out of `appsettings.json`: use the user secrets in development and an environment variable (`OpenIdConnect__ClientSecret`) in production. At the provider, register `https://<your site>/signin-oidc` as redirect URI and allow the scopes `openid`, `profile` and `email`.

## STEP 3. Program.cs

Set up Identity on the forum types **before** `AddYafCore`, and call `AddYafCore` with `useHostIdentity: true`:

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Identity;
using YAF.Core.Context;
using YAF.Core.Extensions;
using YAF.Types.Interfaces;
using YAF.Types.Interfaces.Identity;
using YAF.Types.Models.Identity;

// ASP.NET Core Identity on the forum user and role types, the accounts stay in the forum tables
builder.Services.AddIdentity<AspNetUsers, AspNetRoles>(options =>
    {
        options.User.RequireUniqueEmail = true;
        options.User.AllowedUserNameCharacters = null; // names from the provider, e.g. "Alice Smith"
    })
    .AddDefaultTokenProviders();

builder.Services.ConfigureApplicationCookie(options => options.LoginPath = "/Account/SignIn");

builder.Services.AddAuthentication().AddOpenIdConnect("oidc", "My provider", options =>
{
    var settings = builder.Configuration.GetSection("OpenIdConnect");

    options.Authority = settings["Authority"];
    options.ClientId = settings["ClientId"];
    options.ClientSecret = settings["ClientSecret"];
    options.ResponseType = "code";

    // the result of the login is kept in the external cookie until the callback
    options.SignInScheme = IdentityConstants.ExternalScheme;

    options.Scope.Add("email");

    // many providers send the e-mail address and the name only from the user info endpoint
    options.GetClaimsFromUserInfoEndpoint = true;
    options.ClaimActions.MapUniqueJsonKey("preferred_username", "preferred_username");
    options.ClaimActions.MapUniqueJsonKey("email_verified", "email_verified");
});

builder.Services.AddYafCore(builder.Configuration, "/Forums", useHostIdentity: true);
```

Then, after `app.RegisterAutofac()`, redirect the login and register pages of the forum to your sign-in page, **before** `UseYafCore`:

```csharp
app.Use((context, next) =>
{
    if (context.Request.Path.Equals("/Forums/Account/Login", StringComparison.OrdinalIgnoreCase) ||
        context.Request.Path.Equals("/Forums/Account/Register", StringComparison.OrdinalIgnoreCase))
    {
        // only local return URLs (no redirects to other sites)
        string returnUrl = context.Request.Query["ReturnUrl"];
        returnUrl = returnUrl is ['/', not '/' and not '\\', ..] or "/" ? returnUrl : "/";

        context.Response.Redirect($"/Account/SignIn?returnUrl={Uri.EscapeDataString(returnUrl)}");
        return Task.CompletedTask;
    }

    return next(context);
});

app.UseYafCore(BoardContext.Current.ServiceLocator);
```

## STEP 4. The sign-in page and the callback

The sign-in page starts the login at the provider:

```csharp
app.MapGet("/Account/SignIn", (string returnUrl, SignInManager<AspNetUsers> signInManager) =>
{
    var redirectUrl = $"/Account/SignInCallback?returnUrl={Uri.EscapeDataString(returnUrl ?? "/")}";
    var properties = signInManager.ConfigureExternalAuthenticationProperties("oidc", redirectUrl);

    return Results.Challenge(properties, ["oidc"]);
});
```

The callback signs the user in. A returning user is found by the provider login. The first login links an existing account with the same, confirmed e-mail address, or creates the account like the registration page of the forum does (the roles of the groups for new users, then the forum user):

```csharp
app.MapGet("/Account/SignInCallback", async (
    HttpContext httpContext,
    string returnUrl,
    SignInManager<AspNetUsers> signInManager,
    UserManager<AspNetUsers> userManager) =>
{
    returnUrl ??= "/"; // check that it is a local URL, like in the redirect above

    var info = await signInManager.GetExternalLoginInfoAsync();

    if (info == null)
    {
        return Results.Redirect(returnUrl);
    }

    // a returning user
    var result = await signInManager.ExternalLoginSignInAsync(
        info.LoginProvider, info.ProviderKey, isPersistent: true, bypassTwoFactor: true);

    if (!result.Succeeded)
    {
        if (result.IsLockedOut || result.IsNotAllowed)
        {
            return Results.Forbid();
        }

        // the first login of this provider account
        var email = info.Principal.FindFirstValue(ClaimTypes.Email) ?? info.Principal.FindFirstValue("email");
        var emailVerified = info.Principal.FindFirstValue("email_verified") is "true" or "True";
        var name = info.Principal.FindFirstValue("name") ?? email;

        // an existing account with the address confirmed by the provider (see "Existing accounts" below)
        var user = emailVerified ? await userManager.FindByEmailAsync(email) : null;

        if (user == null)
        {
            user = new AspNetUsers
            {
                Id = Guid.NewGuid().ToString(),
                ApplicationId = BoardContext.Current.BoardSettings.ApplicationId,
                UserName = name,
                LoweredUserName = name.ToLowerInvariant(),
                Email = email,
                LoweredEmail = email.ToLowerInvariant(),
                IsApproved = true,        // the provider checked the user
                EmailConfirmed = emailVerified
            };

            var created = await userManager.CreateAsync(user);

            if (!created.Succeeded)
            {
                // e.g. the e-mail address or the user name is taken
                return Results.Problem(string.Join(" ", created.Errors.Select(e => e.Description)));
            }

            var rolesHelper = BoardContext.Current.Get<IAspNetRolesHelper>();

            await rolesHelper.SetupUserRolesAsync(BoardContext.Current.PageBoardID, user);
            await rolesHelper.CreateForumUserAsync(user, name, BoardContext.Current.PageBoardID);
        }

        await userManager.AddLoginAsync(user, info);

        await signInManager.SignInAsync(user, isPersistent: true, info.LoginProvider);
    }

    await httpContext.SignOutAsync(IdentityConstants.ExternalScheme);

    return Results.Redirect(returnUrl);
});
```

The callback of the sample application also makes the user name unique, checks that the provider sent an e-mail address and only accepts local return URLs.

## Existing accounts and the admin

The install wizard creates the admin account with a password, but with `HostManagesAccounts` there is no password login. To sign in as the admin, the first login of the admin's provider account must be **linked** to the existing account instead of creating a new one. The callback above links an account with the same e-mail address, but **only if the provider confirmed the address** (claim `email_verified` is `true`): otherwise anyone who can choose an e-mail address at the provider could take over an account. Leave the linking out (the sample application has the setting `LinkAccountsByVerifiedEmail`) if you don't trust your provider to verify the addresses.

You can also [install without the wizard](BoardConfiguration-Settings#install-without-the-wizard-410) and set `AdminEmail` to the e-mail address of the admin at the provider.

Existing forum users (e.g. after a migration) are linked the same way at their first login.

## Other providers

Every ASP.NET Core authentication handler works the same way: it signs in to `IdentityConstants.ExternalScheme` and returns to the callback.

* **Entra ID / Azure AD, Keycloak, Auth0, Okta:** OpenID Connect as above, with the authority of the tenant or realm.
* **SAML2:** e.g. [Sustainsys.Saml2](https://github.com/Sustainsys/Saml2) with `options.SignInScheme = IdentityConstants.ExternalScheme`. The e-mail address and the name come as SAML attributes; map them to `ClaimTypes.Email` and `ClaimTypes.Name`.
* **Social logins** (Google, Microsoft, GitHub...): their handlers (`AddGoogle`, `AddMicrosoftAccount`...) work with the same callback.

You can add several handlers; the sign-in page then chooses one (e.g. with a `provider` parameter).

## Logout

The forum's logout ends the sign-in of your application (the Identity cookie), not the session at the provider. While that session is open, the next login doesn't ask for the password again. To log out at the provider too, add a logout page to your application that signs out of the OpenID Connect scheme (`SignOutAsync("oidc")`, the provider must support the end session endpoint) and link to it.

## Troubleshooting

| Problem | Cause and solution |
|---|---|
| `NotSupportedException: Store does not implement IUserLoginStore<TUser>` | The forum user store of YAF.NET 4.1.0 and 4.1.1 has no `IUserLoginStore`. Update to 4.1.2 or later, or register a store with the interface like `SingleSignOn/LoginUserStore.cs` of the sample application: `builder.Services.AddScoped<IUserStore<AspNetUsers>, LoginUserStore>();` |
| "Correlation failed" after the provider login | The correlation and nonce cookies need HTTPS (`SameSite=None`). Run the site with HTTPS, also in development; behind a reverse proxy see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare). |
| The provider shows "invalid redirect_uri" | Register `https://<your site>/signin-oidc` (exactly, with the port) at the provider. |
| A new account instead of the existing one | The e-mail addresses differ or the provider didn't send `email_verified`. Check the claims of the provider (e.g. with `GetClaimsFromUserInfoEndpoint`). |
| The forum still shows the login box | `HostManagesAccounts` is not set. |
| The user is signed in on the site but a guest in the forum | The user signed in with another cookie than `IdentityConstants.ApplicationScheme`, or `AddYafCore` was called without `useHostIdentity: true` (the forum then adds its own cookie). |
