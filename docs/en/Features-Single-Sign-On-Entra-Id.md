# Single Sign-On with Microsoft Entra ID

This document describes how to connect a tenant to Microsoft Entra ID (formerly Azure Active Directory). Read [Single Sign-On](Features-Single-Sign-On) first for the general steps and the options of a connection. The setup page of ASP.NET Zero shows the same instructions, with the addresses ready to copy.

You need an account that can register applications in the [Microsoft Entra admin center](https://entra.microsoft.com). Choose one of the two protocols. With OpenID Connect you renew a client secret, with SAML 2.0 you renew a certificate.

## OpenID Connect

### 1. Create the connection in ASP.NET Zero

1. Open **Administration > Single sign-on** and click **Create new connection**.
2. Choose **Microsoft Entra ID** and **OpenID Connect**, enter a name and click **Continue**. The next step shows the **Redirect URI**.

### 2. Register the application in Microsoft Entra

1. Go to **Entra ID > App registrations** and select **New registration**.
2. Enter a name. Under **Supported account types**, choose **Single tenant only**, then select **Register**.
3. On the **Overview** page, copy the application (client) ID and the directory (tenant) ID.
4. Under **Manage**, select **Authentication**, then **Add Redirect URI**. Choose **Web**, paste the redirect URI from the setup page and select **Configure**.
5. Select **Certificates & secrets > Client secrets > New client secret**. Choose an expiration and select **Add**.
6. Copy the **Value** of the secret. It is not shown again after you leave the page.

> Note the expiration date of the client secret. Nobody can sign in with this connection after that day until you enter a new secret.

### 3. Complete the connection

Go to the **Provider details** step in ASP.NET Zero and enter these values:

| Field | Value |
|---|---|
| **Issuer URL** | `https://login.microsoftonline.com/{directory-id}/v2.0` |
| **Client Id** | The application (client) ID |
| **Client Secret** | The value of the client secret |

Write your own directory ID into the issuer URL. Shared addresses such as `common`, `organizations` and `consumers` are refused, because they accept users of every organization.

The **User ID claim** in the next step is `oid`. It is already filled in. Keep `profile` in the scopes, because Microsoft Entra sends the `oid` claim only with this scope.

Click **Continue** and turn on at least one of the options under **User accounts** in the **Users** step, and enter your domain into **Allowed email domains**. Then run the test and activate the connection in the last step. If the email address is missing in the test result, check that the user has an email address in Microsoft Entra.

> Microsoft Entra does not guarantee that the email address of a user is verified. Turn on **Connect users to the existing account with the same email address** only if your administrators control the email addresses in your directory.

## SAML 2.0

### 1. Create the connection in ASP.NET Zero

1. Open **Administration > Single sign-on** and click **Create new connection**.
2. Choose **Microsoft Entra ID** and **SAML 2.0**, enter a name and click **Continue**. The next step shows the **ACS URL** and the **Entity ID**.

### 2. Create the application in Microsoft Entra

1. Go to **Entra ID > Enterprise apps > All applications** and select **New application**. Create an application of your own, not one from the gallery.
2. Open the application. Under **Manage**, select **Single sign-on**, then **SAML**.
3. Select **Edit** in **Basic SAML Configuration** and enter the addresses:

   | Microsoft Entra field | Value |
   |---|---|
   | **Identifier (Entity ID)** | The **Entity ID** from the setup page |
   | **Reply URL (Assertion Consumer Service URL)** | The **ACS URL** from the setup page |

4. Under **Users and groups**, select **Add user/group** and assign the users who can use the application.
5. In **SAML Certificates**, copy the address of the federation metadata or download the file.

### 3. Complete the connection

In the **Provider details** step of ASP.NET Zero, use **Import from metadata** with the address or the file. You can also copy the values one by one:

| ASP.NET Zero field | Microsoft Entra value |
|---|---|
| **Identity provider entity ID (issuer)** | **Microsoft Entra Identifier** |
| **Sign-on URL** | **Login URL** |
| **Signing certificate** | The certificate in **SAML Certificates**, in Base64 form |

The claims mapping in the **Users** step is filled in with the claims that Microsoft Entra uses:

| Field | Value |
|---|---|
| **User ID claim** | `http://schemas.microsoft.com/identity/claims/objectidentifier` |
| **Email claim** | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` |
| **Name claim** | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname` |
| **Surname claim** | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname` |

The object identifier never changes and is never given to another user. Keep it as the user ID.

Turn on at least one of the options under **User accounts** and enter your domain into **Allowed email domains**.

Run the test in the last step, then activate the connection. If your administrators changed the claims of the application in Microsoft Entra, compare the mapping with **Received claims** in the test result.

## Next

- [Single Sign-On with Google Workspace](Features-Single-Sign-On-Google-Workspace)
