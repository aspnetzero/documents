# Public Web Site

ASP.NET Zero contains a separated application that can be a starting point for your public web site or a landing page for your application. 

Before running the project, we need to install NPM packages using **pnpm**. In order to do that, open a command prompt, navigate to root directory of ***.Web.Public** project and run "**pnpm install**" command. The pinned pnpm version is declared in `package.json` under the `packageManager` field, so [Corepack](https://nodejs.org/api/corepack.html) will activate the correct version automatically (run `corepack enable` once). If you prefer to install pnpm globally instead, see [https://pnpm.io/installation](https://pnpm.io/installation).

After installing the packages, run "**pnpm run create-bundles**" command to generate bundles for JavaScript, CSS and LESS files. ASP.NET Zero automatically watches JavaScript and Style files and updates the bundles. 

Note that, in development time script files are not minified. When you are publishing your application you need to run "**pnpm run build**" command to generate bundles for production environment and then publish the application using Visual Studio (or your favorite tool).

We are ready to run the application using Visual Studio. So, just run the application using Visual Studio and it will display the main page of the Public website project.

<div style="text-align: center;">
    <img src="images/frontend-homepage.png" alt="Frontend home page" class="img-thumbnail text-center" width="700" height="398" />
</div>

There is one page here: **Home Page**. Content of this page is just placeholders and for demo purposes. You can completely remove content and build your page upon your needs. when you update the **logo** in the ASP.NET Zero application panel, the change will also be reflected on the Public Website.

See [metronic 8 landing page theme](https://preview.keenthemes.com/metronic8/demo1/landing.html) for all possibilities and components to build a richer web site.

There is a **Login** link at the top right corner. This link takes the user to the **Login** page to enter the application. After logging in, the user will be redirected back to the public website. Additionally, there is a language switcher dropdown at the top right corner.

## Layout

Layout of front-end pages are located under **Views/Layout** folder:

<img src="images/frontend-layout-views-core.png" alt="Frontend layout views" class="img-thumbnail" />

**\_Layout** is the main layout file that includes scripts and styles. The menu is rendered in **Header component** which is located under Shared/Components.

## New Tenant Registration

When you click "**New Tenant**" link (at the top right area) you are redirected to the edition/plan selection page:

<img src="images/new-tenant-select-edition-2.png" alt="New Tenant Register Edition Selection" class="img-thumbnail" />

Actually, this UI is located in the main application. When you pick an edition, you are redirected to the payment or register form depending on the button you clicked. Register form is shown as below:

<img src="images/tenant-signup-v4.png" alt="Tenant register form" class="img-thumbnail" />

## Single Sign On

Public web site has a login integration to the main application. When you click to login button (at the top right area) you are redirected to the main application. If you are already logged then you automatically
login in the public web site too. If not, you can enter your username and password to login. Then you are redirected back to the public web site and your username is shown at the top right:

<img src="images/public-web-site-login-username.png" alt="public web site login username" class="img-thumbnail" />

To make this working, public web site must know URL of app. This is configured in the **appsettings.json** of the **Web.Public** project, set **AdminWebSiteRootAddress** to root URL of the main application.

The main application must also know the URL of the public web site, because it only redirects to its own pages and to the web sites that you allow. Add the root URL of the public web site to the **RedirectAllowedExternalWebSites** setting. This setting is in the **appsettings.json** of the **Web.Mvc** project, or of the **Web.Host** project if you use the Angular or React UI:

```json
"App": {
  "RedirectAllowedExternalWebSites": "https://www.mydomain.com/"
}
```

Write the full URL, including `https://`. You can separate more than one URL with commas. If every tenant has its own subdomain, use `https://*.mydomain.com/`. If the public web site is not in this list, the user stays in the main application after the login.

This configuration is properly set for the development environment. You should change it when you publish your project.