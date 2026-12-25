# Single Sign-On with Okta

This document describes how to connect a tenant to Okta. Read [Single Sign-On](Features-Single-Sign-On) first for the general steps and the options of a connection. The setup page of ASP.NET Zero shows the same instructions, with the addresses ready to copy.

You need an administrator account in Okta. Choose one of the two protocols. OpenID Connect is easier to maintain, because there is no certificate to renew.

## OpenID Connect

### 1. Create the connection in ASP.NET Zero

1. Open **Administration > Single sign-on** and click **Create new connection**.
2. Choose **Okta** and **OpenID Connect**, enter a name and click **Continue**. The next step shows the **Redirect URI**.

### 2. Create the application in Okta

1. In the Okta Admin Console, go to **Applications and Resources > Applications** and click **Create App Integration**.
2. Choose **OIDC - OpenID Connect** and **Web Application**, then click **Next**.
3. Paste the redirect URI into **Sign-in redirect URIs**.
4. Choose who can use the application under **Assignments** and save.
5. Copy the **Client ID** and the **Client secret**.

### 3. Complete the connection

Go to the **Provider details** step in ASP.NET Zero and enter these values:

| Field | Value |
|---|---|
| **Issuer URL** | `https://{yourOktaDomain}`, for example `https://example.okta.com` |
| **Client Id** | The client ID of the application |
| **Client Secret** | The client secret of the application |

The **User ID claim** in the next step is `sub`. It is already filled in.

If you use a custom authorization server, the issuer URL is `https://{yourOktaDomain}/oauth2/{authorizationServerId}`. The default custom server is `https://{yourOktaDomain}/oauth2/default`.

Click **Continue** and turn on at least one of the options under **User accounts** in the **Users** step, and enter your domain into **Allowed email domains**. Then run the test and activate the connection in the last step.

## SAML 2.0

### 1. Create the connection in ASP.NET Zero

1. Open **Administration > Single sign-on** and click **Create new connection**.
2. Choose **Okta** and **SAML 2.0**, enter a name and click **Continue**. The next step shows the **ACS URL** and the **Entity ID**.

### 2. Create the application in Okta

1. In the Okta Admin Console, go to **Applications and Resources > Applications** and click **Create App Integration**.
2. Choose **SAML 2.0** and click **Next**.
3. Enter the addresses:

   | Okta field | Value |
   |---|---|
   | **Single sign-on URL** | The **ACS URL** from the setup page |
   | **Audience URI (SP Entity ID)** | The **Entity ID** from the setup page |

4. Leave **Name ID format** as **Unspecified**, unless you need another one. Do not use a transient format, because that value changes with every sign-in.
5. Add these under **Attribute Statements (optional)**:

   | Name | Value |
   |---|---|
   | `email` | `user.email` |
   | `firstName` | `user.firstName` |
   | `lastName` | `user.lastName` |

6. Finish the wizard and assign the users who can use the application.

### 3. Complete the connection

Open the **Sign On** tab of the application in Okta and take the metadata of the identity provider from there. In the **Provider details** step of ASP.NET Zero, use **Import from metadata** with its address or its file. You can also copy the issuer, the sign-on URL and the signing certificate one by one.

In the **Users** step, leave **User ID claim** empty to use the NameID, which is the application user name in Okta. If user names can change in your organization, send a value that does not change. For example, add an attribute statement named `userId` with the value `user.getInternalProperty("id")`, which is the ID of the user in Okta, and enter `userId` as the **User ID claim**. Check in the test result that the value arrives.

Turn on at least one of the options under **User accounts** and enter your domain into **Allowed email domains**.

Run the test in the last step, then activate the connection.

## Next

- [Single Sign-On with Microsoft Entra ID](Features-Single-Sign-On-Entra-Id)
