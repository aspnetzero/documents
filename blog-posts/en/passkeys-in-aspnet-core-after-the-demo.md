**Title:** Passkeys in ASP.NET Core: What Happens After the Demo
**Description:** Add passkeys with .NET 10 Identity, then follow one user through a new laptop, a borrowed PC, a lost device, an old security key and two tenants.

# Passkeys in ASP.NET Core: What Happens After the Demo

The demo takes five minutes. You click **Add passkey**, touch the fingerprint reader, sign out, click **Sign in with a passkey**, and you are in. No password, nothing to type, and nothing a phishing site could steal.

The questions come later. What happens when Emma opens the application on a colleague's computer? When her laptop is stolen? When Tom registers the security key he has had since 2017? When the same application serves two customers on two subdomains?

This post builds passkey sign-in with ASP.NET Core Identity in .NET 10, then follows Emma, who works at Contoso, through her first weeks with it. We played her devices with the virtual authenticators of the browser's developer tools, so every result below is a real run. In the second half, we look at how the same cases behave in ASP.NET Zero.

![Emma's two passkeys, one that syncs and one on a security key, and what happened on her laptop, on a borrowed PC, after a theft and on another customer's subdomain](/Images/Blog/passkeys-01-cover.png)

## What a Passkey Is

A passkey is a key pair. The private key stays on the device or in a password manager, and the server stores only the public key. To sign in, the device signs a random challenge from the server, after the user has unlocked it with a fingerprint, a face or a PIN.

Two properties matter for everything that follows:

- **A passkey belongs to one domain.** The browser uses it only on the site it was created for, called the *relying party*. A phishing site on another domain does not get it.
- **A passkey counts as two factors.** Something you have (the device) and something you are or know (the fingerprint or the PIN).

## Synced or Bound to One Device

Users do not choose a type of passkey. Their device chooses for them:

| Where the passkey is kept | Examples | Lost device | Other devices |
|---|---|---|---|
| A password manager that syncs | iCloud Keychain, Google Password Manager, 1Password | The passkey is still in the account | Available on all of them |
| One device | A security key, some laptops | The passkey is gone | Only through that device |

The server can tell which one it got. Two flags in the answer of the browser say whether a passkey *can* be synced and whether it *is* synced. After Emma added one passkey on her laptop and one on a USB key, this is what .NET stored:

| Passkey | Transports | Backup eligible | Backed up |
|---|---|---|---|
| Work laptop | `internal` | true | true |
| YubiKey | `usb` | false | false |

Show these flags to the user. "Synced" next to a passkey tells them it survives a lost phone. Its absence tells them to add a second one.

## The First Version in Plain ASP.NET Core

Since .NET 10, ASP.NET Core Identity supports passkeys itself, and the Blazor Web App template with individual accounts includes them. Without the template, it comes down to four endpoints:

```csharp
// 1. Options for a new passkey of the signed-in user
app.MapPost("/passkeys/creation-options", async (
    ClaimsPrincipal principal, UserManager<AppUser> users, SignInManager<AppUser> signIn) =>
{
    var user = await users.GetUserAsync(principal);
    if (user is null) return Results.Unauthorized();

    var json = await signIn.MakePasskeyCreationOptionsAsync(new()
    {
        Id = await users.GetUserIdAsync(user),
        Name = user.UserName!,
        DisplayName = user.UserName!
    });
    return Results.Content(json, "application/json");
}).RequireAuthorization();

// 2. Check the passkey the browser created, and save it
app.MapPost("/passkeys", async (
    PasskeyInput input, ClaimsPrincipal principal, UserManager<AppUser> users, SignInManager<AppUser> signIn) =>
{
    var user = await users.GetUserAsync(principal);
    if (user is null) return Results.Unauthorized();

    var attestation = await signIn.PerformPasskeyAttestationAsync(input.CredentialJson);
    if (!attestation.Succeeded) return Results.BadRequest(attestation.Failure.Message);

    attestation.Passkey.Name = input.Name;
    await users.AddOrUpdatePasskeyAsync(user, attestation.Passkey);
    return Results.Ok();
}).RequireAuthorization();

// 3. Options for a sign-in without a user name
app.MapPost("/passkeys/request-options", async (SignInManager<AppUser> signIn) =>
    Results.Content(await signIn.MakePasskeyRequestOptionsAsync(null), "application/json"));

// 4. Sign in with the answer of the browser
app.MapPost("/passkeys/sign-in", async (PasskeyInput input, SignInManager<AppUser> signIn) =>
{
    var result = await signIn.PasskeySignInAsync(input.CredentialJson);
    return result.Succeeded ? Results.Ok() : Results.Unauthorized();
});

public record PasskeyInput(string CredentialJson, string? Name);
```

The browser side is short too, because current browsers read and write these options as JSON:

```javascript
const response = await fetch('/passkeys/request-options', { method: 'POST' });
const options = PublicKeyCredential.parseRequestOptionsFromJSON(await response.json());
const credential = await navigator.credentials.get({ publicKey: options });

await fetch('/passkeys/sign-in', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ credentialJson: JSON.stringify(credential) })
});
```

Add antiforgery checks to these endpoints, as the template does. The store needs the passkey table of the Identity schema version 3.

## A Few Weeks with Passkeys

We ran the template with these cases. This is what happened, and what each case asks of your design.

### Day One: The Laptop

Emma signs in with her password, adds a passkey and names it "Work laptop". The next morning she opens the login page and does not type anything. The template marks the email field with `autocomplete="username webauthn"` and asks the browser for a passkey in the background. The browser offers the passkey in the email field, and one fingerprint later she is in.

This is called *conditional mediation*, or autofill. Without it, users must notice a second button. With it, they find the passkey where they used to type.

### Day Three: A Borrowed PC

Emma is in a meeting room and uses a colleague's computer. It has none of her passkeys. The template answered: "No passkey was provided by the authenticator."

On a real computer, the browser usually offers one more way first: a QR code that she scans with her phone, which holds a synced passkey. Not every user has one. The password, or a second passkey on a security key, is what gets her in.

**Keep a second way in.** For most applications, that is the password with two-factor authentication. Passkeys are added next to it, not instead of it, until every user has at least two.

### Week Two: The Security Key

Emma adds a USB security key as her second passkey. It is bound to the key: `usb`, not eligible for backup. Then her laptop is stolen. We removed its authenticator, signed in with the security key, and deleted the "Work laptop" passkey from the account.

The thief still needs to unlock the laptop to use the passkey on it. Deleting it from the account makes it useless even if they can.

### Tom's Old Key

Tom from the same company has an older security key. It can create passkeys, but it can not store them on the key itself. The server has to tell it which passkey to use, so it can only answer when the user name is known.

The default of .NET is to *prefer* a passkey that the browser can find without a user name, a discoverable one. Tom's key could not make one, so the registration succeeded with the other kind. Then:

| Tom signs in | Result |
|---|---|
| Without typing his email | Refused: "No passkey was provided by the authenticator." |
| With his email typed first | Signed in |

The template asks for the email when it is there, so Tom gets in. A login page that never asks for a user name would let Tom register a passkey he can never use. If yours is such a page, require discoverable passkeys:

```csharp
builder.Services.Configure<IdentityPasskeyOptions>(options =>
    options.ResidentKeyRequirement = "required");
```

With this setting, the browser refused to create Tom's passkey. He found out while he was adding it, not a week later at the login page.

### Two Customers, Two Subdomains

The application serves Contoso at `contoso.example.com` and Northwind at `northwind.example.com`. We ran the same template on `contoso.localhost` and `northwind.localhost`. Emma's passkey, created on Contoso, was not offered on Northwind at all.

That is because .NET uses the host of the page as the relying party when you do not set one. You can set it to the parent domain, `example.com`. Then one passkey works on every subdomain, and the browser offers it on all of them. Decide this **before the first passkey is created**. A passkey belongs to its relying party for good, so changing the domain later means that every user registers again.

## What Is Still Missing

The template is a single application with cookies and one kind of user. For a multi-tenant product, more is needed:

- **Tokens instead of cookies.** The sign-in methods of `SignInManager` are made for cookie sign-in. An Angular or React client that uses tokens needs the lower level `IPasskeyHandler<TUser>` and its own place for the state of each ceremony. With more than one server, that place must be shared.
- **The tenant.** A passkey identifies a user, but in which tenant? Look the user up only in the current tenant, and refuse a passkey of another one.
- **A switch per customer.** Some customers want passkeys on the first day, others not yet.
- **The rest of the login rules.** Inactive users, unconfirmed email addresses, lockout after failed attempts, a forced password change, and the login attempts that your administrators read.

## The Same Passkeys in ASP.NET Zero

ASP.NET Zero has passkey sign-in since version 15.5, built on the same passkey support of ASP.NET Core Identity, for Angular, React and MVC.

**Turning it on.** It is off by default. The host turns it on under **Administration > Settings > User Management**, and from then on it applies to every tenant. A tenant administrator can turn it off again for the users of that tenant, but can not turn it on while the host has it off.

**Adding a passkey.** Users add passkeys from the **Passkeys** page in their user menu. A name is required, so that they can tell their passkeys apart later. The Angular UI suggests one from the browser, such as "Chrome on Windows".

![Adding a passkey: the name is required](/Images/Blog/passkeys-02-add.png)

The page lists every passkey with its name and creation time. In the Angular UI, a passkey that is backed up gets a **Synced** label, from the flags we saw above.

![The Passkeys page of a user, with one passkey](/Images/Blog/passkeys-03-list.png)

**Signing in.** The login page gets a **Sign in with a passkey** button. The user picks the tenant first, or is already on its subdomain. The browser then offers the passkeys of the site, without a user name.

![The login page with the Sign in with a passkey button below the password form](/Images/Blog/passkeys-04-login.png)

**The rules.** A passkey replaces the password. It does not skip the rest of the login:

| Situation | With a passkey |
|---|---|
| The user has two-factor authentication | Not asked: the passkey already counts as two factors |
| The user must change the password | Still has to |
| Inactive user or tenant | Refused |
| Email confirmation is required and missing | Refused |
| Locked-out user | Refused |
| Failed checks of a user's passkey | Count toward the lockout, which also blocks the password |
| The passkey belongs to a user of another tenant | Refused |
| The tenant requires [single sign-on](https://aspnetzero.com/blog/per-tenant-saml-and-openid-connect-in-aspnet-core) | Only its emergency access users may use a passkey |

Every passkey sign-in, successful or not, is saved in the login attempts.

**The relying party.** The setting `Authentication:Passkey:ServerDomain` is empty by default. Then the relying party is the host of the page that asks for the passkey, so on tenant subdomains, every tenant has its own passkeys, just as in our test. Set it to your parent domain to share them across subdomains. The server still accepts only passkeys of users of the current tenant.

```json
"Authentication": {
  "Passkey": {
    "ServerDomain": "example.com"
  }
}
```

**More than one server.** The challenge of each ceremony is kept in the cache for five minutes and used once. With more than one server, use a shared cache such as Redis.

## What It Does Not Do

- **No autofill.** Users click **Sign in with a passkey**. The email field does not offer passkeys.
- **No administrator page for passkeys.** An administrator can not see or remove the passkeys of another user. A user who lost a device signs in with the password and removes the passkey, or the administrator locks or deactivates the account.
- **No passkey-only accounts.** There is no setting that turns passwords off for users who have a passkey.
- **No mobile app sign-in.** The MAUI app does not support passkeys.
- **No last-used date.** The list shows when a passkey was created, not when it was last used.

## When Something Else Is the Better Choice

- **Your customers sign in through their own identity provider:** let the provider handle passkeys. Microsoft Entra ID, Okta and Google Workspace support them, and your application only sees a single sign-on.
- **You want accounts without any password:** start with passkeys next to passwords anyway, and look at the numbers after a few months. Remove passwords only for users who have two passkeys, or one that is synced.
- **Your users share computers all day,** in a shop or on a ward: a passkey on a personal phone, used with a QR code, or a security key on a lanyard works better than one on the shared computer.

Whatever you choose, show users which of their passkeys are synced, and ask for a second one when none is. That one label prevents most of the calls to your support desk.

## Learn More

- [Passkeys in ASP.NET Zero](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Angular-Passkeys): Settings, configuration and the database.
- [Enable passkeys in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/passkeys/): The passkey support of ASP.NET Core Identity.
- [Passkey terms](https://passkeys.dev/docs/reference/terms/): Relying party, discoverable credentials, synced and device-bound passkeys.
- [Per-Tenant SSO in ASP.NET Core](https://aspnetzero.com/blog/per-tenant-saml-and-openid-connect-in-aspnet-core): When a customer wants its own identity provider instead.
