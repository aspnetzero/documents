# Single Sign-On

Each tenant can connect ASP.NET Zero to its own identity provider, so that its users sign in with the account of their organization. **SAML 2.0** and **OpenID Connect** are supported, with ready-made settings for Okta, Microsoft Entra ID and Google Workspace. Any other identity provider that supports one of these protocols can be used too.

Tenant administrators set up the connection themselves. A guided page shows the steps at the identity provider, gives them the values to copy and tests the connection before it is used.

The same feature is available in the MVC, Angular and React UIs. The screens and labels in these documents are the same in all three.

<img src="images/features-sso-page.png" alt="Single sign-on page" class="img-thumbnail" />

This feature is separate from the **OpenID Connect** and **WS-Federation** options of the social and external logins. Those keep working as before. Use single sign-on when a tenant brings its own identity provider, when you need SAML, or when the tenant wants to forbid password logins.

## How it works

1. The user selects the tenant on the login page and clicks **Sign in with {connection name}**.
2. ASP.NET Zero sends the user to the identity provider of that tenant.
3. The identity provider sends the answer to an address that belongs to one connection of one tenant.
4. The server validates the answer against the settings of that connection, finds or creates the user and opens the session.

An answer that was created for one tenant is refused at the address of another tenant, even if both tenants use the same identity provider. The tenant is taken from the address, never from a cookie or a header. Each answer can be used once, and only in the browser that started the sign-in.

## Host settings

The feature is configured in the `appsettings.json` file of the **Web.Host** project (Angular and React) or the **Web.Mvc** project (MVC):

```json
"Authentication": {
  "Sso": {
    "IsEnabled": "true",
    "AllowPrivateNetworkAddresses": "false",
    "SessionLifetimeHours": "12"
  }
}
```

| Setting | Description |
|---|---|
| **IsEnabled** | Turns the feature on or off for every tenant. |
| **AllowPrivateNetworkAddresses** | Tenant administrators type the addresses that the server connects to. For that reason, addresses in a private network are refused by default. Set it to `true` only if the identity provider is in your own network and you trust your tenant administrators. |
| **SessionLifetimeHours** | How long a single sign-on session lasts. The user must sign in again after that, so a user who was disabled at the identity provider loses access within this period. |

> When you set `IsEnabled` to `false`, the single sign-on requirement of the tenants is not applied either. Users can sign in with their passwords again.

### Who manages the connections

By default, tenants manage single sign-on themselves. To change this, sign in as a host user and open **Administration > Settings > Tenant management**. Then turn **Tenants can manage single sign-on themselves** off.

<img src="images/features-sso-host-setting.png" alt="Host setting for single sign-on management" class="img-thumbnail" />

The setting applies to every tenant. When it is off:

- The **Single sign-on** page disappears from the menu of the tenants, and the server refuses every request that would read or change the connections.
- Users keep signing in with the existing connections, and the single sign-on requirement stays in place.
- Host users can still manage the connections of a tenant. Open the **Tenants** page and use **Login as this tenant**.

### Deployment requirements

- **HTTPS:** The application and the identity provider must both use https.
- **Root address:** The addresses that you register at the identity provider are built from `App:ServerRootAddress` (Web.Host) or `App:WebSiteRootAddress` (Web.Mvc). Set it to the public address of the application before you create connections. If you change it later, register the new addresses at the identity provider. The same applies if the address contains `{TENANCY_NAME}` and you change the tenancy name of a tenant.
- **Shared cache:** If you run more than one instance of the application, or Web.Host and Web.Mvc on the same database, use a shared cache such as Redis. A sign-in that is in progress is kept in the cache for 10 minutes, and every instance must be able to read it. Without a shared cache, the other instances also notice a changed setting or a closed session only after their own cached value expires.
- **Security key:** Client secrets are encrypted with a key that is derived from `Authentication:JwtBearer:SecurityKey`. If you change that key, enter the client secrets of the OpenID Connect connections again.

## Permissions

The **Single sign-on** page is in the **Administration** menu of the tenant.

| Permission | Allows |
|---|---|
| **Single sign-on** | Opening the page. |
| **Creating single sign-on connections** | Creating connections. Setting one up completely also needs the editing permission. |
| **Editing single sign-on connections** | Editing, testing, activating and deactivating connections, and publishing or discarding changes. |
| **Deleting single sign-on connections** | Deleting connections. |
| **Enforcing single sign-on** | Requiring single sign-on and choosing the emergency access users. Adding a user also needs the **Users** permission. |

> These permissions decide who can sign in to the tenant. Give them only to users whom you trust with every account of the tenant.

The permissions have no effect while the host does not let tenants manage single sign-on.

## Setting up a connection

Click **Create new connection** on the **Single sign-on** page. The setup page has five steps, and **Continue** saves the current one. You can leave the page and come back later, because a connection may be incomplete until you test it.

1. **Identity provider:** Choose the provider, the protocol and a name. The name is shown on the login page.
2. **Application at the provider:** Follow the steps to create an application at the identity provider. The addresses to enter there are ready to copy.
3. **Provider details:** Import the metadata of the application (SAML 2.0) or enter its values (OpenID Connect).
4. **Users:** Check the claims mapping and decide who gets an account.
5. **Test and activate:** Sign in once in a separate window, check the result and activate the connection.

<img src="images/features-sso-setup-provider.png" alt="First step of the single sign-on setup" class="img-thumbnail" />

The second step shows the instructions for the provider that you chose:

<img src="images/features-sso-setup-application.png" alt="Instructions for the application at the identity provider" class="img-thumbnail" />

These documents describe the whole setup for each provider:

- [Okta](Features-Single-Sign-On-Okta)
- [Microsoft Entra ID](Features-Single-Sign-On-Entra-Id)
- [Google Workspace](Features-Single-Sign-On-Google-Workspace)

For any other identity provider, choose **Other provider with OpenID Connect** or **Other provider with SAML 2.0**.

A tenant can save up to 10 connections, but only one is active at a time. This makes it possible to prepare and test a new connection while users sign in with the current one.

### OpenID Connect details

| Field | Description |
|---|---|
| **Redirect URI** | Shown in the second step. Register this address at the identity provider. |
| **Issuer URL** | The address of the identity provider. You can also paste the address of its discovery document. ASP.NET Zero reads the other addresses from that document. |
| **Client Id** and **Client Secret** | Created by the identity provider. The secret is never shown again after you save it. If you change the issuer URL, you must enter it again. |
| **Scopes** | `openid profile email` by default. |

### SAML 2.0 details

The second step shows the addresses to register at the identity provider:

| Field | Description |
|---|---|
| **ACS URL (reply URL)** | The address that receives the answers of the identity provider. |
| **Entity ID (audience)** | The name of this application for the identity provider. |
| **Metadata address of this application** | For identity providers that can read the metadata of the application. It has the same value as the entity ID. |

You enter the details of the identity provider in the third step. The easiest way is **Import from metadata**: select the metadata file, enter the address of the metadata, or paste the XML. This fills in the following fields. You can also enter them yourself.

| Field | Description |
|---|---|
| **Identity provider entity ID (issuer)** | The entity ID of the identity provider. |
| **Sign-on URL** | The address that users are sent to. |
| **Signing certificate** | The X.509 certificate of the identity provider, in PEM or Base64 form. It must have an ECDSA key, or an RSA key of at least 2048 bits. The page shows who the certificate belongs to and when it expires. |

### Claims mapping

The mapping tells ASP.NET Zero which value is which. It is filled in when you choose the identity provider, and you can change it. After a test, the fields suggest the claims that the identity provider sent.

| Field | Description |
|---|---|
| **User ID claim** | The value that identifies the user. It must never change and must never be given to another person. For SAML, leave it empty to use the NameID. |
| **Email claim** | Used to find an existing account or to create a new one. |
| **Name claim** and **Surname claim** | Used when an account is created. |

> Do not use an email address as the user ID if you can avoid it. Email addresses change, and they can be given to another person later.

Choose the user ID claim before your users start to sign in. Accounts are connected to the value of this claim, so changing it later removes those connections. See [Changing the identity provider or the user ID claim](#changing-the-identity-provider-or-the-user-id-claim).

### User accounts

When a user signs in for the first time, ASP.NET Zero does one of the following:

| Situation | Result |
|---|---|
| **Connect users to the existing account with the same email address** is on, and there is such an account | The user is connected to that account. |
| **Create an account automatically when a new user signs in** is on, and there is no account with that email address | A new account is created. It gets the default roles of the tenant and counts toward its user limit. |
| Otherwise | The sign-in is refused. |

Both options are off by default. Turn on at least one of them for a new connection. Otherwise no user can be connected to an account, so the test fails and the connection cannot be activated.

The following rules apply to both options:

- **Allowed email domains** must contain the domain of the email address. Subdomains are not included, so enter each one.
- The sign-in is refused if the identity provider says that the email address is not verified.

An existing account is connected only if its own email address is confirmed in ASP.NET Zero. Otherwise someone could register with the address of another person and wait for that person to sign in. Ask the user to confirm the address first with the activation email.

After the first sign-in, the account is connected to the user ID. Later changes of the email address do not affect it.

> Turn on connecting by email only if your organization controls the email addresses at the identity provider. Anyone who can change an email address there can sign in to the account with that address.

### Testing a connection

**Test** opens the sign-in page of the identity provider in a new window. Sign in there, and the result appears on the setup page. A test never changes your own session, creates an account or connects one. If your browser blocks the new window, the test runs in the same tab and brings you back.

<img src="images/features-sso-test-result.png" alt="Result of a connection test" class="img-thumbnail" />

The result shows the claims that the identity provider sent, the values that were read from them and what would happen to the user.

When a test fails, the message says what is wrong and what to do. If two values do not match, for example the audience or the issuer, both are shown. **Technical detail** has the exact reason. A failed test changes nothing for your users.

The following problems have their own message:

- The signature cannot be verified.
- The issuer, the audience or the address belongs to another application.
- The answer has expired or is not valid yet, because one of the clocks is wrong.
- The email address or the user ID is missing.
- The client ID or the client secret is not accepted.

A connection can be activated only after a successful test. Every change except the name makes the previous test outdated, so test the connection again after you edit it.

## Changing the active connection

You can edit the active connection at any time. Your users keep signing in with the active settings until you publish the changes:

1. Select **Actions > Edit** and make your changes. The connection now has the **Unpublished changes** badge.
2. Test it. The test uses the unpublished changes.
3. Click **Publish changes** after a successful test. Users sign in with the new settings from then on.

<img src="images/features-sso-test-draft.png" alt="Failed test of unpublished changes" class="img-thumbnail" />

To go back to the active settings, select **Actions > Discard unpublished changes**.

Changes to a connection that is not active are usually saved directly, because nobody signs in with it. If users are already connected through it and you change the protocol, the identity provider or the user ID claim, the changes are kept as unpublished changes until you activate the connection.

### Changing the identity provider or the user ID claim

Accounts are connected to the user ID that one identity provider sends in one claim. With another protocol, issuer or user ID claim, the same value may belong to another person. When you publish such a change:

- The connections between the users and their accounts are removed.
- Everyone who has signed in through this connection is signed out.
- Users are connected to their accounts again by email address at their next sign-in.

> Turn on **Connect users to the existing account with the same email address** before you test and publish such a change. If users are already connected through this connection, the change cannot be published without it. Also make sure that the email addresses of the accounts are confirmed. Users with an unconfirmed address cannot sign in with single sign-on until they confirm it.

When you activate a different connection, users must be connected again too, because each connection has its own connected users. Turn on the same option in the new connection. It is not checked in this case, and without it the existing users cannot sign in with single sign-on. The connected users of the previous connection are kept, and nobody is signed out.

### Deactivating or deleting a connection

**Actions > Deactivate** turns single sign-on off until you activate a connection. **Actions > Delete** also removes the connections between the users and their accounts. Both sign out everyone who has signed in through that connection, including you if you are one of them.

## Signing in

When a connection is active, the login page shows **Sign in with {connection name}** next to the other login options. A tenant must be selected to see the button.

- ASP.NET Zero does not ask for its own two-factor authentication after a single sign-on login. Set it up at the identity provider.
- **Remember me** has no effect. The session ends after `SessionLifetimeHours`.
- Logging out of ASP.NET Zero does not log the user out of the identity provider.

## Renewing the signing certificate

Identity providers renew their SAML signing certificate from time to time. A connection accepts two certificates, so users are not interrupted:

1. Create the new certificate at the identity provider, but do not activate it yet.
2. Paste it into **Second signing certificate** in the **Provider details** step.
3. Test the connection and publish the changes.
4. Activate the new certificate at the identity provider.
5. When users can sign in, remove the old certificate, then test and publish again.

ASP.NET Zero warns the administrators of the tenant with a notification 30 days before the last certificate of the active connection expires. The expiry date is also in the list of connections. An expired certificate is not accepted.

OpenID Connect connections need no such step, because the keys are read from the identity provider. However, client secrets can expire. ASP.NET Zero cannot see that date, so note it yourself.

## Requiring single sign-on

A tenant can require single sign-on, so that its users can no longer sign in any other way. Three conditions must be met first:

- A connection is active.
- The active connection was tested successfully after its last change.
- At least one **emergency access user** is active, has a password and has the **Enforcing single sign-on** permission.

Then click **Require single sign-on**. Everyone except the emergency access users is signed out and must sign in with single sign-on. This includes you if you are not an emergency access user.

<img src="images/features-sso-login-required.png" alt="Login page when single sign-on is required" class="img-thumbnail" />

| Login method | When single sign-on is required |
|---|---|
| Password, passkey | Only emergency access users |
| Password flow of OpenIddict (`grant_type=password`) | Not available, not even for emergency access users |
| QR code, one-time code by email or SMS | Not available |
| Social and external logins | Not available |
| Registration | Not available |
| Password reset | Only emergency access users |
| Switching to a linked account in this tenant from another tenant | Not available |
| Impersonation by the host | Available |
| API keys | Available |

These rules are applied on the server, not only on the login page.

While single sign-on is required, the active connection cannot be deactivated or deleted. You can still edit it and publish the changes, or switch to another connection.

> The MAUI mobile application does not support single sign-on. Its users cannot sign in while single sign-on is required.

### Emergency access users

Emergency access users can still sign in with their password or passkey, for example when the identity provider is down. They use the **Emergency access** link on the login page.

- Each emergency sign-in is recorded and reported to the administrators of the tenant with a notification.
- The last emergency access user who can manage the requirement cannot be removed, deactivated or deleted. Changes to roles, permissions and organization units that would take the **Enforcing single sign-on** permission from that user are refused too.
- Turn on two-factor authentication for these accounts, because only a password protects them. The page shows a warning when it is off.
- Choose at least two users, and keep the password of one of them in a safe place.

## History of changes

**Actions > History** shows who changed a connection, when, and the old and new values. It is available when entity history is enabled in the application, and it needs the **Full Change History** permission.

- Changes of the active connection appear when they are published.
- The client secret is never written to the history. Only the time of its last change is recorded.

The audit logs contain every other operation, for example tests, activations and changes of the single sign-on requirement.

## Security checks

The following checks always apply and cannot be turned off:

- The signature, the issuer, the audience and the validity period of every answer. A clock difference of 3 minutes is accepted, with one exception: a SAML answer is refused as soon as the `NotOnOrAfter` time of its subject confirmation has passed.
- The answer must belong to a sign-in that was started in the same browser, for the same connection, within the last 10 minutes.
- An answer that was already used is refused.
- **Microsoft Entra ID (OpenID Connect):** The issuer URL must contain the ID of one directory, and the user must belong to it. Shared addresses such as `common` are refused.
- **Google (OpenID Connect):** The Google Workspace domain of the user must be in **Allowed email domains**. All Google accounts have the same issuer, so this check is what separates the organizations.

## Limitations

- Users must start on the login page of ASP.NET Zero. Sign-ins that start at the identity provider, for example from its application dashboard, are refused.
- Encrypted SAML assertions and signed SAML requests are not supported.
- Groups and roles of the identity provider are not read. Manage roles in ASP.NET Zero.
- Single logout and SCIM provisioning are not supported.
- The public website does not support signing in with single sign-on.

## Troubleshooting

Users see only a short reason when a sign-in is refused. Test the connection to get the details and what to do.

| Message on the login page | What to check |
|---|---|
| The sign-in request has expired or was already used. | The user waited longer than 10 minutes, used the back button or started at the identity provider. If it happens often on more than one server, check the shared cache. |
| The response of your identity provider could not be verified. | Common reasons are a wrong certificate, a wrong entity ID and a clock that is not correct. |
| This single sign-on connection is not available. | The connection was deactivated or is incomplete, for example because its last signing certificate has expired. |
| Your identity provider did not complete the sign-in. | The user is not assigned to the application at the identity provider, or canceled the sign-in. |
| Your identity provider refused the request of this application. | The client ID or the client secret is wrong, or the secret has expired. |
| Your identity provider could not be reached. | The server cannot connect to the issuer URL. Check the firewall and `AllowPrivateNetworkAddresses`. |
| The identity provider settings do not match the connection. | The **Issuer URL** must be exactly the issuer of the identity provider. |
| Your account belongs to an organization that may not sign in here. | Microsoft Entra ID: the user belongs to another directory. Google: the Google Workspace domain of the user is not in **Allowed email domains**. |
| Your identity provider did not send the value that identifies you. | The **User ID claim** is not in the answer, or the SAML NameID is transient. Compare the mapping with **Received claims**. |
| Your identity provider did not send a valid email address. | The **Email claim** is not in the answer, or the user has no email address at the identity provider. |
| Your identity provider has not verified your email address. | The user must verify the address at the identity provider. |
| Your email domain may not sign in with this connection. | The domain of the email address is not in **Allowed email domains**. Subdomains must be entered separately. |
| There is no account for this user. | Both options under **User accounts** are off, or the user has no account and automatic creation is off. |
| Another account already uses this email address. | An account with this address exists, but connecting by email is off, or the account is already connected to another user of the identity provider. |
| The email address of the existing account is not confirmed. | The user must confirm the address with the activation email first. |

The reason of every refused sign-in is also written to the application logs.

| Problem on the setup page | What to check |
|---|---|
| The **Single sign-on** page is not in the menu. | The user needs the **Single sign-on** permission, the host setting must be on, and `Authentication:Sso:IsEnabled` must be `true`. |
| The connection cannot be tested. | Some required details are missing. The last step says so. |
| The connection cannot be activated. | It has no successful test, or it was changed after the last one. If the test says that the user has no account, turn on one of the options under **User accounts**. |
| The changes cannot be published because existing accounts must be linked again by email address. | You changed the protocol, the identity provider or the user ID claim, and users are already connected. Turn on **Connect users to the existing account with the same email address**, test again, then publish. |

## Next

- [Okta](Features-Single-Sign-On-Okta)
