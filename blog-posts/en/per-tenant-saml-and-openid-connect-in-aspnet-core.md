**Title:** Per-Tenant SSO in ASP.NET Core: SAML and OpenID Connect
**Description:** Your enterprise customer wants SSO. Add per-tenant OpenID Connect and SAML to a multi-tenant ASP.NET Core app, with working code and a checklist.

# Your Enterprise Customer Wants SSO: Per-Tenant SAML and OpenID Connect in ASP.NET Core

The deal is almost done. Then the customer's security team sends a form, and one line says: "Users must sign in through our identity provider (SAML 2.0)."

Another customer asked for the same thing last month, but they use Microsoft Entra ID and prefer OpenID Connect. Your application has one login page, one user table and one place in `Program.cs` where authentication is configured.

This post follows two made-up customers of the same multi-tenant application. Northwind Medical wants SAML. Contoso Logistics wants OpenID Connect. We look at what such a form really asks, build the OpenID Connect half in plain ASP.NET Core, and list what is still missing. Then we set up both customers with the single sign-on feature of ASP.NET Zero and try to break it.

![Anna signs in through the identity provider of Northwind with SAML, Emma through the one of Contoso with OpenID Connect](/Images/Blog/tenant-sso-01-cover.png)

## What the Form Really Asks

"Do you support SSO?" is rarely one question. These are the ones behind it. Copy the first two columns and answer them for your own application before the call. The last column is the answer for ASP.NET Zero 16.1, which we use in the second half.

| Question | Why they ask | ASP.NET Zero 16.1 |
|---|---|---|
| SAML 2.0, OpenID Connect or both? | Their provider or their policy may allow only one | Both |
| Can we set it up ourselves? | They do not want to send you secrets by email | Yes |
| Can you turn passwords off for our users? | A password that still works bypasses their rules | Yes |
| What if our provider is down? | Someone must still get in | Emergency access users |
| Do you enforce MFA? | They already do, at their provider | Left to their provider |
| Are accounts created automatically? | Nobody wants to invite 400 people by hand | Optional |
| Are accounts removed automatically (SCIM)? | People leave, and their access must end | No |
| Can users start from our app portal? | They click a tile there, not your login page | No |
| Do you map our groups to roles? | They manage access in one place | No |
| Does signing out end both sessions? | Shared computers | No |

A clear "no" with a workaround is better than a vague "yes" that their security team tests a week later.

## Why One AddOpenIdConnect Is Not Enough

The usual setup has one authority, one client ID and one secret, all read at startup. For a second customer you would add a second scheme and deploy again. By the tenth customer, your release calendar depends on when their IT department has time.

You need one scheme per tenant, created from data while the application runs. ASP.NET Core can do that. First, the registration in `Program.cs`:

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie();

// Not AddOpenIdConnect(): that would register a scheme without a client ID.
builder.Services.AddSingleton<IPostConfigureOptions<OpenIdConnectOptions>, OpenIdConnectPostConfigureOptions>();
builder.Services.AddSingleton<ITenantConnectionStore, TenantConnectionStore>();
builder.Services.AddSingleton<TenantOidcSchemes>();

var app = builder.Build();

app.Use(async (context, next) =>
{
    if (context.Request.Path.StartsWithSegments("/signin-oidc", out var tenant))
    {
        var schemes = context.RequestServices.GetRequiredService<TenantOidcSchemes>();
        await schemes.EnsureAsync(tenant.Value!.Trim('/'));
    }

    await next();
});

app.UseAuthentication();

app.MapGet("/{tenant}/login", async (string tenant, TenantOidcSchemes schemes) =>
{
    var scheme = await schemes.EnsureAsync(tenant);
    return scheme is null
        ? Results.NotFound()
        : Results.Challenge(new AuthenticationProperties { RedirectUri = $"/{tenant}" }, [scheme]);
});

app.MapGet("/{tenant}", (string tenant, HttpContext context) =>
    context.User.FindFirstValue("tenant") == tenant
        ? Results.Text($"{context.User.FindFirstValue("email")} signed in to {tenant}")
        : Results.Unauthorized());

app.Run();
```

Then the class that turns a row of your connections table into a scheme:

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Extensions.Options;

public record TenantConnection(string Tenant, string Authority, string ClientId, string ClientSecret);

public interface ITenantConnectionStore
{
    Task<TenantConnection?> FindAsync(string tenant);
}

public class TenantOidcSchemes(
    ITenantConnectionStore store,
    IAuthenticationSchemeProvider schemes,
    IOptionsMonitorCache<OpenIdConnectOptions> cache,
    IPostConfigureOptions<OpenIdConnectOptions> postConfigure)
{
    public async Task<string?> EnsureAsync(string tenant)
    {
        var connection = await store.FindAsync(tenant);
        if (connection is null)
        {
            return null;
        }

        var scheme = $"oidc-{connection.Tenant}";

        cache.GetOrAdd(scheme, () => CreateOptions(scheme, connection));
        schemes.TryAddScheme(new AuthenticationScheme(scheme, null, typeof(OpenIdConnectHandler)));

        return scheme;
    }

    private OpenIdConnectOptions CreateOptions(string scheme, TenantConnection connection)
    {
        var options = new OpenIdConnectOptions
        {
            Authority = connection.Authority,
            ClientId = connection.ClientId,
            ClientSecret = connection.ClientSecret,
            ResponseType = "code",
            CallbackPath = $"/signin-oidc/{connection.Tenant}",
            MapInboundClaims = false
        };

        options.Scope.Add("email");

        options.Events.OnTokenValidated = context =>
        {
            var token = context.Principal!;

            context.Principal = new ClaimsPrincipal(new ClaimsIdentity(
            [
                new Claim("tenant", connection.Tenant),
                new Claim("issuer", context.SecurityToken.Issuer),
                new Claim("sub", token.FindFirstValue("sub")!),
                new Claim("email", token.FindFirstValue("email") ?? "")
            ], scheme));

            return Task.CompletedTask;
        };

        postConfigure.PostConfigure(scheme, options);
        return options;
    }
}
```

What is left is your own `TenantConnectionStore`, which reads the row of the tenant from your database. We ran this against two separate Keycloak realms, one per customer. Anna landed on `/northwind`, and her cookie got a 401 on `/contoso`. An answer meant for Northwind was refused at Contoso's callback address.

Four details cost the most time when they are missed:

- **Do not call `AddOpenIdConnect()` for the shared services.** It also registers a scheme without a client ID, and the authentication middleware prepares that scheme on every request. In our first attempt every page answered with a 500.
- **Create the scheme on the callback too.** Schemes live in the memory of one process. If the answer arrives after a restart or on another server, that process has never seen the scheme. That is what the small middleware is for.
- **Copy only the claims you need.** The customer controls what their provider puts into the token. If you add your `tenant` claim to the claims they sent, their administrator can send a `tenant` claim of their own. We added one with the value `contoso` at Northwind's provider. The code above ignores it.
- **Remove the cached options when a connection changes.** Call `cache.TryRemove(scheme)` after an update, on every server. Otherwise the old secret stays in use until the next restart.

## Do Not Match Accounts by Email

After the first sign-in, you have to decide which account this person is. Email is the obvious key and the wrong one.

The [OpenID Connect specification](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability) says that the issuer and the subject together are the only claims you can rely on as a stable identifier for a user. Microsoft is more direct about the email claim in its [ID token reference](https://learn.microsoft.com/en-us/entra/identity-platform/id-token-claims-reference): "Never use it for authorization or to save data for a user."

So store the link as tenant, issuer and subject. Use email at most once, to find the existing account on the first sign-in, and only when all of these are true:

- the connection belongs to that tenant,
- the domain is on a list that the tenant approved,
- the address of the existing account was confirmed.

## What Is Still Missing

The code above is enough for one trusted customer. Before you offer it to everyone, there is more to build:

- **SAML.** ASP.NET Core has no built-in SAML handler. [ITfoxtec.Identity.Saml2](https://github.com/ITfoxtec/ITfoxtec.Identity.Saml2) and [Sustainsys.Saml2](https://github.com/Sustainsys/Saml2) are open source, and [ComponentSpace](https://www.nuget.org/packages/ComponentSpace.Saml2) sells a commercial component. Use one of them. Do not check XML signatures yourself.
- **A setup page and a test.** The settings come from someone you have never met, about a system you cannot see. They need a way to try them before their colleagues do.
- **Turning passwords off** without locking the customer out when their provider fails.
- **Certificate renewal** for SAML.
- **Protection for your own server.** It now downloads documents from addresses that customers type in. Do not let it reach your internal network.

You can build all of this. We did, for ASP.NET Zero 16.1, on top of ITfoxtec.Identity.Saml2. The rest of the post shows how it behaves, so you can also use it as a list of cases for your own version.

## The Customer Sets It Up

The administrator of the tenant opens **Administration > Single sign-on** and follows five steps. Nobody has to deploy anything or send a secret by email.

![The second step lists the addresses and attribute names to enter at the identity provider, each with a copy button](/Images/Blog/tenant-sso-03-application.png)

The addresses contain the tenant and the connection, so two customers never share one. For Okta, Entra ID and Google Workspace, this step shows the menu names of that provider. In the next step, Northwind imports the metadata of its provider, which fills in the entity ID, the sign-on address and the signing certificate.

For this post, Keycloak 26.8 played the provider of both customers, SAML for Northwind and OpenID Connect for Contoso. If you try this with a provider on your own machine, set `Authentication:Sso:AllowPrivateNetworkAddresses` to `true`. By default the server refuses private addresses.

## No Activation Without a Successful Test

The **Activate** button stays disabled until someone has signed in with these exact settings. The test opens in a new window. It creates no account and does not touch the session of the administrator.

We forgot the attributes at the provider on purpose:

![The failed test says that no valid email address arrived and shows that the provider sent only a NameID](/Images/Blog/tenant-sso-04-failed-test.png)

This page answers most support questions before they reach you: what the provider sent, what the application expected, and where to fix it.

The **Users** step decides who gets in. Connecting people to existing accounts by email and creating new accounts are two separate options, and both are off by default. Northwind turned on the first one, Contoso turned on both. This is what happened:

| User | Situation | Result |
|---|---|---|
| Anna, Northwind | Has an account with a confirmed address | Connected to that account |
| Tom, Northwind | Has an account, address not confirmed | Refused |
| Mia, Northwind | Has no account | Refused |
| Lucas, Contoso | Has no account | Account created |

After the first sign-in, the user ID from the provider is what counts, not the email address.

## Requiring Single Sign-On

Northwind's security team wants passwords gone. The danger is obvious: if the provider is down or the settings break, nobody can get in to repair them.

That is why the button is disabled until at least one emergency access user exists, who is active, has a password and may manage this setting.

![The single sign-on page with an active connection, one emergency access user and the requirement turned on](/Images/Blog/tenant-sso-05-requirement.png)

After we turned it on, the password of a normal user was refused by the API as well, not only hidden on the login page. The emergency user could still sign in, and the administrators got a notification about it. Contoso did not notice any of this:

![Northwind sees only the single sign-on button and an emergency access link, while Contoso still sees the password form](/Images/Blog/tenant-sso-02-login-pages.png)

Choose two emergency users, turn on two-factor authentication for both, and keep one password in a safe place.

## Answers in the Wrong Place

The application must also refuse a real, correctly signed answer when it arrives in the wrong place. We caught Northwind's SAML answer in the browser and sent it again, with a new sign-in for each case. Only the last row reused an answer:

| What we sent | Result |
|---|---|
| The answer, to the right address | Signed in |
| The answer, to an address of Contoso | Refused |
| The answer, from another browser | Refused |
| The answer with Anna's email changed to Nora's | Refused, the signature no longer matches |
| The first answer a second time | Refused |

If you write your own version, make these five rows your first integration tests.

## Renewing the Certificate

SAML connections often break on a date that nobody remembers. The provider signs its answers with a certificate, and certificates expire. Entra ID, for example, [creates them for three years by default](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/tutorial-manage-certificates-for-federated-single-sign-on).

We first did it the wrong way and let the provider switch to a new key without telling the application. The next sign-in failed. Then we did it in this order:

1. Create the new certificate at the provider, but do not activate it yet.
2. Import the metadata again. The application now holds both certificates.
3. Test, then publish the change. Until then, users keep signing in with the old settings.
4. Activate the new certificate at the provider.

![Two signing certificates are saved for the same connection, and both are accepted](/Images/Blog/tenant-sso-06-certificates.png)

Anna could sign in while the change was unpublished and again after the switch. The administrators of the tenant get a warning 30 days before the last certificate expires.

OpenID Connect does not need these steps, because the keys are read from the provider. If your customer lets you choose, choose OpenID Connect. Client secrets can still expire, so write that date down.

## What It Does Not Do

- **No SCIM.** When someone leaves the customer, they can no longer sign in through the provider, but their account stays until an administrator removes it. API keys keep working.
- **No sign-in from the provider's app portal.** Users start on your login page. A link to that page in the portal is a workable substitute.
- **No group or role mapping.** Roles are managed in the application.
- **No single logout, encrypted assertions or signed SAML requests.**
- **No mobile sign-in.** The MAUI app does not support single sign-on, so its users are locked out when a tenant requires it.

## When Something Else Is the Better Choice

- **One customer, one provider:** a single `AddOpenIdConnect` with settings from configuration. You can move to per-tenant schemes later.
- **Several applications that share the same customers:** an identity broker in front of all of them. [Keycloak](https://www.keycloak.org/) is open source and can pass sign-ins on to the SAML or OpenID Connect provider of each customer. We have [a guide for using it with ASP.NET Zero](https://aspnetzero.com/blog/integrating-aspnetzero-with-keycloak-mvc).
- **SCIM or directory sync is a hard requirement:** look at a hosted identity service that includes it, and compare its price per connection with your contract.

Whichever you choose, store the issuer and the subject for every linked account from the start. Changing from email to a stable identifier later means asking every user to prove who they are again.

## Learn More

- [Single Sign-On](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Single-Sign-On): All settings, security checks and limitations.
- [Okta](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Single-Sign-On-Okta), [Microsoft Entra ID](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Single-Sign-On-Entra-Id) and [Google Workspace](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Single-Sign-On-Google-Workspace): Step-by-step guides for each provider.
- [The State of .NET Auth in 2026](https://aspnetzero.com/blog/the-state-of-net-auth-in-2026): How the authentication options in .NET compare.
