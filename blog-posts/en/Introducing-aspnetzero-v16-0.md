**Title:** Introducing ASP.NET Zero v16.0
**Description:** ASP.NET Zero v16.0 moves to .NET 11 and ABP 12.1, lets Power Tools upgrade your customized project to the latest release, and migrates the Angular forms to Signal Forms. It also adds role-based mass notifications, webhook test events, switching back to the original linked account, cookie consent with Google Consent Mode v2 and many security improvements.

# Introducing ASP.NET Zero v16.0

We are excited to announce the release of **ASP.NET Zero v16.0**! This major release moves the solution to **.NET 11** and **ABP 12.1**, and it makes moving to a new release much easier: **Power Tools can now upgrade your customized project for you**.

v16.0 also migrates the Angular forms to **Signal Forms**, adds features that many of you have asked for over the years, and hardens several security-sensitive areas of the application.

As this is a major version, it contains some breaking changes. Please read the **Breaking Changes and Upgrade Notes** section near the end of this post before you upgrade.

Here is a detailed look at what is new in v16.0.

## 🚀 Upgraded to .NET 11

ASP.NET Zero v16.0 runs on **.NET 11**. All projects now target `net11.0`, and the MAUI app targets `net11.0-android` and `net11.0-ios`. The SDK is pinned in `global.json`:

```json
{
  "sdk": {
    "version": "11.0.100",
    "rollForward": "latestFeature",
    "allowPrerelease": false
  }
}
```

All Microsoft packages have moved to their .NET 11 versions, including **EF Core 11**, ASP.NET Core 11 and `Microsoft.Extensions.AI` 11. The Dockerfiles now use the `mcr.microsoft.com/dotnet/aspnet:11.0` and `mcr.microsoft.com/dotnet/sdk:11.0` images.

Some other package updates need your attention:

- **Stripe.net 53:** `SessionCreateOptions.PaymentMethodTypes` has been renamed to `AllowedPaymentMethodTypes`, and it works differently now. The `Payment:Stripe:PaymentMethodTypes` setting is no longer a fixed list. Instead, it filters the payment methods that Stripe considers eligible for the session.
- **Duende.IdentityModel:** `IdentityModel` is discontinued and continues as `Duende.IdentityModel`. The ConsoleApiClient sample now uses the `Duende.IdentityModel.Client` namespace.
- **.NET MAUI 11** and **CommunityToolkit.Maui 17**. The `Microsoft.Maui.Controls.Compatibility` package has been removed. It has no .NET 11 release, and the mobile app does not use it.
- **Abp.AspNetZeroCore 7.0**, Swashbuckle 11, HtmlSanitizer 11 and updated versions of every other NuGet package.

To build a v16.0 project, install the [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0).

## 🏗️ Upgraded to ABP 12.1

ASP.NET Zero v16.0 upgrades the underlying ASP.NET Boilerplate packages to **ABP 12.1**. ABP 12.0 moves the framework to .NET 11, and ABP 12.1 adds several fixes and security improvements. Highlights include:

- **.NET 11:** All ABP packages target `net11.0`. Package references that are now part of the .NET 11 shared framework have been removed.
- **Two-factor login on ASP.NET Core Identity 11:** Identity 11 validates a security stamp in the two-factor cookie. `AbpSignInManager` now writes it, so cookie-based two-factor logins keep working.
- **SignalR hubs kept apart:** The generic `IOnlineClientManager<T>` is back. An application with more than one hub can keep the connections of each hub separate again, both in memory and on Redis.
- **Redis online clients:** `RedisOnlineClientStore.GetAllAsync` now returns online clients with all of their properties instead of empty values.
- **`/AbpAppView/Load` is disabled by default:** This endpoint is only used by the legacy AngularJS integration. It now accepts only `.cshtml` paths and returns `404` unless you turn it on with `IsAppViewLoadingEnabled`.
- **Quartz 4:** `Abp.Quartz` now uses Quartz 4, which is not source compatible with Quartz 3. `JobBase.Execute` returns a `ValueTask` and takes a `CancellationToken`, and the scheduling methods take builder actions. This only affects you if you use `Abp.Quartz`.
- **MailKit 5:** `MailKitEmailSender` uses the new `ISendRequest` based API of MailKit 5. If you override it, apply the same change to your code.
- **Time zone mappings:** The Windows and IANA time zone mappings now come from current CLDR data. Some mappings change, for example `America/Vancouver` now maps to `British Columbia Standard Time`. Deprecated time zone ids such as `Europe/Zaporozhye` are no longer mapped, so if you have stored them in settings, update them.

You can read the details here:

- [ABP v12.0 Release Notes](https://github.com/aspnetzero/aspnetboilerplate/releases/tag/v12.0.0)

## 🔄 Upgrade Your Project with Power Tools

Until now, moving a customized ASP.NET Zero project to a new release has been manual work: download the new version, compare it with your project and merge the changes by hand. Starting with this release, **Power Tools does this for you**.

The upgrade compares three folders: the clean template your project started from, your project, and the clean template of the new release. Files that only ASP.NET Zero changed are updated, files that only you changed are left alone, and files that you both changed are merged. Only the edits that really overlap are handed back to you with conflict markers.

![The upgrade summary in Power Tools](/Images/Blog/power-tools-upgrade-04-analyze.png)

- **Safe to try:** Analysis, planning and every dry run are read-only. Changes are applied on a new git branch behind a backup tag, and a single click or command rolls them back.
- **The clean templates come with your license:** Power Tools downloads both clean templates for you, named after your project. Your source code stays on your machine, unless you turn on the optional AI assistant below.
- **A readiness score** tells you how much manual work to expect before you change anything.
- **Your own C# code too:** Migration rules find the places in your code that a release changed, and rewrite what can be rewritten safely, such as moved namespaces and renamed types.
- **Five guided phases in the UI, or one command per step** in the terminal. The UI always shows the next thing to do, and everything left for you after the upgrade is gathered in one to-do list. Both write the same files, so you can switch between them at any time.
- **An AI assistant can propose the merges (optional):** If you use Claude Code, Codex CLI or Cursor CLI, Power Tools can ask it to resolve the remaining conflicts. It sends the files only after you agree, under your own account, and you review and accept every proposal yourself.

To start, update Power Tools and run the upgrade from your project folder:

```bash
dotnet tool update -g AspNetZero.PowerTools
aspnetzero-powertools upgrade
```

We have written a separate post that walks through a complete upgrade:

- [Upgrade Your ASP.NET Zero Project with Power Tools](https://aspnetzero.com/blog/upgrade-your-aspnet-zero-project-with-power-tools)
- [Upgrading Your Project with Power Tools Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Upgrade)

## ⚡ Power Tools Improvements

Power Tools also gets several long-requested code generation features in this release.

### Choose Where the Menu Item Goes

The Entity Information step has a new **Choose in menu** button. It opens your project's real menu and shows where the menu item of the entity will go. You can move the item next to any other item, or create a new group for it, including groups under **Administration**.

![Choose the menu location in Power Tools](/Images/Blog/power-tools-choose-in-menu.png)

The choice is saved as `MenuPlacement` in the entity JSON file, so the menu item stays in the same place when you generate the entity again. It works for Angular, React and MVC.

### Default Sorting

You can now choose one or more default sort columns for an entity, each ascending or descending. The generated list page uses this order until the user clicks a column header, and lookup tables and dropdowns of the entities that reference it list its records in the same order.

![Default sorting in Power Tools](/Images/Blog/power-tools-default-sorting.png)

### Decimal Precision

Decimal properties have a new **Precision** field, such as `18,2`. The precision is applied to the database column, to the step of the form input, and to the number of decimal places in lists and detail views. Decimal values in the generated Angular, React and MVC pages are also formatted for the current language.

![Decimal precision in Power Tools](/Images/Blog/power-tools-decimal-precision.png)

### Return the Id from CreateOrEdit

A common need is to use the id of a record right after it is saved. With the new **Return Id from CreateOrEdit** option, the generated `CreateOrEdit`, `Create` and `Update` methods return the id of the saved record:

```csharp
// Default
public virtual async Task CreateOrEdit(CreateOrEditProductDto input)

// With "Return Id from CreateOrEdit"
public virtual async Task<int> CreateOrEdit(CreateOrEditProductDto input)
```

![Return Id from CreateOrEdit option in Power Tools](/Images/Blog/power-tools-return-id.png)

The option is off by default, so existing entities generate the same code as before.

### Signal Forms and Template Fixes

- **Signal Forms:** For v16.0 projects, Power Tools generates the Angular create and edit forms with Signal Forms. v15.5 projects keep their `ngModel` forms.
- **Template fixes:** The Angular, React and MVC templates have been tested with UI tests, and the problems they found have been fixed. This includes navigation properties of multilingual entities, dropdowns under zoneless change detection in Angular, master-detail pages, and file fields in non-modal MVC pages.
- **A safer local UI:** The Power Tools UI listens on `127.0.0.1` only, and its API answers only the page that Power Tools opened. When port 5678 is taken, a free port is used.
- **Works offline:** The template editor is now part of the package instead of being loaded from a CDN.
- **Stays up to date:** A badge in the header tells you when your license covers a newer ASP.NET Zero release than your project's.

You can read more here:

- [Power Tools Web UI](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Using-Web-UI)
- [Creating the Entity JSON File Manually](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Creating-Entity-Json-File-Manually)

## 🅰️ Angular Forms Moved to Signal Forms

The Angular UI now builds its forms with [Angular Signal Forms](https://angular.dev/guide/forms/signals/overview) instead of template-driven `ngModel` forms. Create and edit modals, account pages, settings pages, workflow forms and demo pages have all been migrated.

Before (v15.5, simplified):

```html
<form #productForm="ngForm" novalidate (ngSubmit)="save()">
    <input id="ProductName" name="name" type="text" class="form-control"
           [(ngModel)]="product.name" #nameInput="ngModel" required maxlength="128" />
    <validation-messages [formCtrl]="nameInput"></validation-messages>
</form>
```

After (v16.0, simplified):

```typescript
readonly product = signal(toProductFormModel(new ProductEditDto()));

readonly productForm = form(
    this.product,
    (product) => {
        required(product.name);
        maxLength(product.name, 128);
    },
    { submission: { action: async () => this.save() } }
);
```

```html
<form [formRoot]="productForm">
    <input id="ProductName" type="text" class="form-control" [formField]="productForm.name" />
    <validation-messages [field]="productForm.name" />
</form>
```

The solution includes helpers for Signal Forms: `toFormModel` and `fromFormModel` convert between NSwag DTOs and form models, the `mustMatch` and `passwordComplexity` rules validate passwords, and `<validation-messages>` shows the errors of a Signal Forms field.

**Your own template-driven forms keep working** after the upgrade, so you can migrate them at your own pace. The exceptions are forms that use one of the removed directives:

| Removed | Use instead |
|---|---|
| The `validateEqual` directive | The `mustMatch(path, otherPath)` rule |
| The `requireDigit`, `requireLowercase`, `requireUppercase`, `requireNonAlphanumeric` and `requiredLength` directive | The `passwordComplexity(path, () => setting)` rule |
| The `data` model of `password-input-with-show-button` | `value`, bound with `[formField]` or `[(value)]` |

[Migrating to Signal Forms Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Migrating-To-Signal-Forms-Angular)

## 🔐 Security Improvements

v16.0 contains a number of security improvements:

- **Tamper-proof account links:** Password reset, email activation and email change links are now protected with AES-256-GCM, using a key derived from `Authentication:JwtBearer:SecurityKey` and bound to the purpose of the link. Changing an email address now also has to be confirmed with a single-use link that is sent to the current address and is valid for 24 hours.
- **Tamper-proof `enc_auth_token`:** The encrypted token used by SignalR, chat attachments and profile pictures is protected the same way. It is now read from the query string only on the two endpoints that need it.
- **Subscription and payment APIs:** Entity history, subscription, invoice and payment history APIs now require permissions, and a payment can only be used by a subscription manager of its tenant or by a caller that holds its payment token. PayPal orders are also checked for their status, amount and currency before they are captured.
- **Authenticator setup:** The QR code for authenticator apps is now generated by your own server instead of a third-party QR code service, which received the secret key and the user's email address. The setup modal also shows the setup key with a copy button, so users who cannot scan the QR code can enter it manually. New secret keys are 160 bits long.

  ![Authenticator setup key](/Images/Blog/two-factor-setup-key.png)

- **Audit logs:** Tenants now see only the exception message in audit logs, including the Excel export. Hosts and single-tenant applications still see the full stack trace.
- **Inactive tenants:** Logging in to an inactive tenant now returns `403 Forbidden` instead of `401 Unauthorized`.
- **Azure Key Vault with managed identity:** Applications that run in Azure can now connect to Azure Key Vault with their managed identity, so no client secret needs to be stored in the configuration:

  ```json
  "AzureKeyVault": {
    "IsEnabled": "true",
    "KeyVaultName": "my-vault",
    "UseManagedIdentity": "true",
    "ClientId": ""
  }
  ```

  Leave `ClientId` empty to use the system-assigned identity, or set it to use a user-assigned identity.

You can read more here:

- [Two Factor Authentication](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Angular-Two-Factor-Authentication)
- [Azure Key Vault Support](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Angular-Azure-Key-Vault)

## 🔔 Notifications, Webhooks and Chat

### Mass Notifications to Roles

Mass notifications can now target **roles**, in addition to users and organization units. A role reaches the users who have it directly or through one of their organization units, and each user is notified only once.

![Mass notification to roles](/Images/Blog/mass-notification-roles.png)

[Mass Notifications Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Mass-Notifications)

### Test and Resend Webhooks

The webhook subscription detail page has two new actions:

- **Send test event:** Sends a ping (`App.TestWebhook`) or a sample payload of one of the subscribed events, so subscribers can check their endpoint without waiting for a real event. Test requests carry the `abp-webhook-test: true` header, so the endpoint can tell them apart from real events.
- **Resend failed events:** Sends again every event of the subscription that never got a successful response in the selected range, from the last hour up to the last 30 days. Events are sent oldest first, and they keep their event id, so receivers can drop duplicates.

![Webhook subscription actions](/Images/Blog/webhook-subscription-actions.png)

[Webhooks Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Webhooks)

### Desktop Notifications and Chat

- **Native desktop notifications:** The archived Push.js library has been replaced with the browser's Notifications API in all three UIs. The notification settings dialog now has a **Desktop Notifications** section, where users can allow desktop notifications for their browser.
- **Chat connections:** The chat hub tracks its connections separately from the common hub again. Chat messages and notifications are no longer sent to the connections of the other hub, which saves work and Redis traffic, and the online status in chat is correct again.

[Notifications Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Angular-Notifications)

## 👥 User, Role and Account Improvements

- **Reset role permissions:** The edit role modal has a new **Reset to default permissions** button for static roles. It brings the permissions of the role back to the defaults defined in the application.

  ![Reset to default permissions](/Images/Blog/role-reset-default-permissions.png)

- **Switch back to the original account:** After switching to a linked account, the user menu shows a **Switch back to** item that returns you to the account you started from. Before, the only way back was to log out and log in again. Impersonation is kept when you switch back.

  ![Switch back to the original account](/Images/Blog/linked-account-switch-back.png)

- **Add friend:** The add friend dialog no longer lists users who are already your friends or whom you have blocked, and it loads the users as soon as it opens.
- **External logins:** After returning from an external identity provider, the Angular and React UIs show a "Completing your sign-in..." message instead of the login form, so users no longer click login again.

  ![Completing the sign-in after an external login](/Images/Blog/external-login-completing.png)

- **GDPR collected data:** Each "download collected data" request used to create a new file that was never deleted. Now only the latest file of each user is kept.

You can read more here:

- [Role Management](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Angular-Role-Management)
- [User Menu](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Angular-User-Menu)

## 🍪 Cookie Consent with Google Consent Mode v2

The unmaintained cookieconsent 3.1.1 library has been replaced with [vanilla-cookieconsent](https://github.com/orestbida/cookieconsent) 3.3 in the Angular, React and MVC UIs. Users can accept or reject all optional cookies, or choose the categories they allow, and they can change their choice at any time with the **Cookie preferences** link.

![Cookie consent banner](/Images/Blog/cookie-consent-banner.png)

The banner supports **Google Consent Mode v2**. Set your Google Analytics 4 or Google Tag Manager id, and ASP.NET Zero loads the tag with Consent Mode, so Google only uses the storage that the user has agreed to:

```json
"CookieConsent": {
  "GoogleTagId": "G-XXXXXXXXXX"
}
```

Cookie consent is off by default. A host administrator can turn it on under **Administration > Settings > User Management**, and each tenant can turn it on or off for its own users.

[Cookie Consent Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Angular-Cookie-Consent)

## 🧰 Frontend Tooling and Fixes

- **Vitest instead of Karma:** Karma is deprecated, so the Angular unit tests now run with Vitest, the default test runner of Angular CLI. Tests run in Node.js with jsdom, so Chrome is no longer needed. Run them with `pnpm test` in the `angular` folder.
- **Removed `@angularclass/hmr`:** The unused HMR packages and configuration have been removed. Angular CLI's built-in HMR (`pnpm run hmr`) already does this job.
- **Angular date pickers in the user's time zone:** When the user's time zone differs from the browser's, the Angular date pickers now show and send the correct day. Before, they could show the wrong day and query the records of the previous day.
- **Web.Host UI login:** Fixed the login of the Web.Host `/Ui` page, which looped back to the login page.

## 🔄 Package Updates

This release keeps the frontend stacks up to date:

- **Angular 22.3** with **ng-zorro-antd 22.2**
- **React 19.3**, **Ant Design 6.7** and **Vite 8.4**
- **SignalR 11** in all UIs
- **i18next 27** and **react-i18next 18** in React
- **jQuery 4.1** and **select2 4.2** in MVC. `select2-compat.js` has been removed, because select2 4.2 fixes the issue it worked around.
- **pnpm 12.26**. pnpm 12 writes a self-pin block to the lockfile, so use pnpm 12 for frozen installs.
- Updated NuGet and NPM packages across the solution

## ⚠️ Breaking Changes and Upgrade Notes

Please review the following before you upgrade:

- **.NET 11 SDK:** v16.0 projects require the .NET 11 SDK.
- **Database migrations:** v16.0 adds three EF Core migrations, for the payment token, the user's collected data file and webhook test events. Run the Migrator or `dotnet ef database update` after upgrading.
- **Payment endpoints:** Payment endpoints now take a `paymentToken`. If you have custom payment pages, pass it on, and regenerate your service proxies.
- **Account links:** Password reset, email activation and email change links sent before the upgrade no longer work, so users need to request new ones. Changing the JWT signing key also invalidates outstanding links.
- **Angular forms:** If your own forms use `validateEqual` or the password complexity directives, migrate them to Signal Forms or keep a copy of the directives in your project.
- **Angular unit tests:** If you have written your own tests, change the Jasmine APIs they use to their Vitest equivalents, such as `jasmine.createSpy` to `vi.fn`.
- **Webhooks:** `IWebhookAttemptAppService` has been renamed to `IWebhookSendAttemptAppService`.
- **Removed constant:** `AppConsts.DefaultPassPhrase` has been removed, because nothing uses it anymore.
- **Stripe:** Review your `Payment:Stripe:PaymentMethodTypes` setting, as explained in the .NET 11 section.
- **ABP 12:** Review the Quartz, MailKit and time zone changes in the ABP section if they apply to your application.

## 🔗 Additional Resources

Full changelog and commit history for v16.0 are available here:

📢 v16.0 Release Notes:
[https://github.com/aspnetzero/aspnet-zero-core/releases/tag/v16.0.0](https://github.com/aspnetzero/aspnet-zero-core/releases/tag/v16.0.0)

📢 v16.0 RC-1 Release Notes:
[https://github.com/aspnetzero/aspnet-zero-core/releases/tag/v16.0.0-rc.1](https://github.com/aspnetzero/aspnet-zero-core/releases/tag/v16.0.0-rc.1)

## 🙏 Conclusion

ASP.NET Zero v16.0 moves your applications to .NET 11 and ABP 12.1, and with the new upgrade in Power Tools, moving to this release and the ones after it is easier than ever. Together with Signal Forms in Angular, the new Power Tools features, role-based mass notifications, webhook test events and the security improvements, it gives your applications a modern and secure foundation.

We hope you enjoy building with v16.0.

For questions, suggestions, or support, feel free to reach us at:
📩 **[info@aspnetzero.com](mailto:info@aspnetzero.com)**
