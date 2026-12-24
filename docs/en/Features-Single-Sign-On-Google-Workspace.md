# Single Sign-On with Google Workspace

This document describes how to connect a tenant to Google Workspace. Read [Single Sign-On](Features-Single-Sign-On) first for the general steps and the options of a connection. The setup page of ASP.NET Zero shows the same instructions, with the addresses ready to copy.

OpenID Connect is recommended for Google Workspace. It identifies users with a value that never changes. With SAML 2.0, Google identifies users by their primary email address by default, and that address can change.

## OpenID Connect

You need a project in the Google Cloud Console.

### 1. Create the connection in ASP.NET Zero

1. Open **Administration > Single sign-on** and click **Create new connection**.
2. Choose **Google Workspace** and **OpenID Connect**, enter a name and click **Continue**. The next step shows the **Redirect URI**.

### 2. Create the client in Google Cloud

1. Open the **Clients** page of the Google Cloud Console and click **Create client**. If Google asks you to set up the consent screen first, complete it.
2. Choose a web application.
3. Add the redirect URI from the setup page to the authorized redirect URIs of the client and save.
4. Copy the client ID and the client secret.

### 3. Complete the connection

Go to the **Provider details** step in ASP.NET Zero and enter these values:

| Field | Value |
|---|---|
| **Issuer URL** | `https://accounts.google.com` (filled in) |
| **Client Id** | The client ID |
| **Client Secret** | The client secret |

In the **Users** step, enter the domain of your Google Workspace into **Allowed email domains**, for example `example.com`. The **User ID claim** is `sub`, which is already filled in.

Turn on at least one of the options under **User accounts**. Otherwise the test of a new connection fails, because no user can be connected to an account.

**Allowed email domains** is always required for Google. Every Google account has the same issuer, so ASP.NET Zero accepts only the users whose Google Workspace domain is in this list. Personal Gmail accounts are always refused.

Run the test in the last step, then activate the connection.

## SAML 2.0

You need a super administrator account in the Google Admin console.

### 1. Create the connection in ASP.NET Zero

1. Open **Administration > Single sign-on** and click **Create new connection**.
2. Choose **Google Workspace** and **SAML 2.0**, enter a name and click **Continue**. The next step shows the **ACS URL** and the **Entity ID**.

### 2. Create the application in Google Workspace

1. In the Google Admin console, go to **Apps > Web and mobile apps** and select **Add App > Add custom SAML app**.
2. Enter a name and continue.
3. Download the metadata of the identity provider and continue. You can also copy the SSO URL, the entity ID and the certificate.
4. Enter the addresses:

   | Google field | Value |
   |---|---|
   | **ACS URL** | The **ACS URL** from the setup page |
   | **Entity ID** | The **Entity ID** from the setup page |

5. Add these attributes with **Add mapping** and finish:

   | Google Directory attribute | App attribute |
   |---|---|
   | Primary email | `email` |
   | First name | `firstName` |
   | Last name | `lastName` |

6. Open **User access**, turn the application on for your users and save. Google says that this can take up to 24 hours.

### 3. Complete the connection

In the **Provider details** step of ASP.NET Zero, select the file that you downloaded under **Import from metadata > Metadata file**.

In the **Users** step, leave **User ID claim** empty to use the NameID, which is the primary email address by default. If the primary email address of a user changes, ASP.NET Zero no longer recognizes that user. If this can happen in your organization, use OpenID Connect or send another attribute that does not change and enter its name as the **User ID claim**.

Turn on at least one of the options under **User accounts** and enter your domain into **Allowed email domains**.

Run the test in the last step, then activate the connection.

## Next

- [Single Sign-On](Features-Single-Sign-On)
