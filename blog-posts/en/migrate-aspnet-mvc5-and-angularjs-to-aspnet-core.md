**Title:** Migrate ASP.NET MVC 5 and AngularJS to ASP.NET Core
**Description:** Move an ASP.NET MVC 5 and AngularJS application to ASP.NET Core and Angular without a rewrite: your code, your pages and your data, with real numbers from test runs.

# Still on ASP.NET MVC 5 and AngularJS? Move to ASP.NET Core and Angular Without a Rewrite

The application works. It has run for years, it pays the bills, and nobody wants to touch it. But it is built on ASP.NET MVC 5, Web API 2 and Entity Framework 6, and its pages are written in AngularJS.

[Support for AngularJS ended](https://docs.angularjs.org/misc/version-support-status) at the end of 2021. ASP.NET MVC 5 runs only on the .NET Framework, which gets security fixes but no new features. Every year, the libraries you depend on drop one more old version, and the developers who know AngularJS move on.

This post looks at why this move is harder than an ordinary upgrade, and at the usual ways to make it. Then we follow one real project, **Acme.PhoneBook**, from ASP.NET Zero 11.4.0 on MVC 5 to 16.0.0 on ASP.NET Core and Angular, with the numbers from our own test runs.

![Four steps from ASP.NET MVC 5 and AngularJS to ASP.NET Core and Angular: port, upgrade, rebuild the pages, bring the database](/Images/Blog/legacy-migration-01-cover.png)

## Two Migrations, Not One

Most migration guides cover one layer. This one has three, and each of them breaks on its own:

| Layer | Before | After | What breaks |
|---|---|---|---|
| Server | ASP.NET MVC 5, Web API 2, OWIN, `Global.asax` | ASP.NET Core | `System.Web`, `HttpPostedFileBase`, OWIN startup, bundles, Web API routes |
| Data | Entity Framework 6 | Entity Framework Core | Fluent API, raw SQL, the migration history, the names of keys and indexes |
| Pages | AngularJS | Angular | Everything. AngularJS code does not run in Angular |

The server code can be translated, mostly line by line. The pages can not. An AngularJS controller with `$scope` and `ng-repeat` has to be written again as an Angular component.

## The Usual Options

**Rewrite from scratch.** Start a new solution and copy the business logic over. It is the cleanest result, and the most common way to fail. The old application keeps changing while the new one is built, and the new one has to catch up with years of small fixes that nobody wrote down.

**Migrate step by step.** Microsoft describes an [incremental migration](https://learn.microsoft.com/en-us/aspnet/core/migration/fx-to-core/): an ASP.NET Core application sits in front of the old one and sends every request it can not answer yet to it, with YARP. On the client side, [ngUpgrade](https://angular.dev/reference/upgrade) lets AngularJS and Angular run in one page while you move the components one by one. Both work, and both mean running two of everything, sometimes for a year.

**Port everything at once.** Move the code in one go on a branch, repair what does not build, rebuild the pages and convert the database. It takes weeks, not months, but only if most of the work can be done by a tool.

### Four Questions to Settle First

Whatever you choose, answer these before you start:

1. **Which code is really yours?** In many applications, a large part of the code came from a template, a framework or a sample, and was never changed. That code already exists for the new platform. You only have to carry over what you wrote or changed.
2. **Which pages are still used?** Delete the others first. Every page you delete is one less page to rebuild.
3. **Can the application stop for an hour?** The database has to change. If old and new can not take turns, you need the step-by-step way.
4. **Who tests each page?** A page that compiles can still behave differently. Write down who opens which page before the day you go live.

The first question decides how much work a port is. If your application started from ASP.NET Zero, you know the answer exactly: the template of the release you started from is the part you did not write.

## Your Changes, Not Your Whole Project

Power Tools compares three things: the clean MVC 5 template of the release your project started from, your project, and the clean ASP.NET Core template of the same release number. A file you never changed is simply replaced by its ASP.NET Core version. A file only you wrote is carried over and rewritten. Only files that both you and ASP.NET Zero changed are merged.

This is the same three-way merge that the [Power Tools upgrade](https://aspnetzero.com/blog/upgrade-your-aspnet-zero-project-with-power-tools) uses between two releases. The port is one more step in front of it. Until 11.4.0, both product lines shared their release numbers and most of their server code, so a project on MVC 5 11.4.0 first moves to ASP.NET Core 11.4.0, and from there it takes the normal upgrade.

![Three versions of the code: the clean MVC 5 template, your project and the clean ASP.NET Core template of the same release](/Images/Blog/legacy-migration-02-three-way.png)

To find the new place of each file, the port uses a map of the two templates. On a clean 11.4 download, it found the counterpart of 96.5% of the code files of the AngularJS edition. Files it can not place are listed for you.

## Step 1: Port the Project

Run Power Tools in the folder of the project. It sees that the project is on the old line and offers the port. The preview builds the ported project in a folder of its own. Your project is not touched.

```powershell
cd D:\Projects\Acme.PhoneBook
dotnet tool install -g AspNetZero.PowerTools
aspnetzero-powertools upgrade port
```

This is what the preview said about Acme.PhoneBook, a project with its own module for people, phones and groups and changes in about thirty template files:

![The preview of the port: 27 files carried over, 29 merged, 16 AngularJS files waiting for the Angular app and 9 files with conflicts](/Images/Blog/legacy-migration-03-preview.png)

| | Files |
|---|---|
| Files of your own, carried over | 27 |
| Template files you changed, merged | 29 (13 settled automatically, 9 with conflicts) |
| Configuration and project files of .NET Framework, translated or listed | 7 |
| AngularJS files, for the page step | 16 |
| Entity Framework 6 migrations, replaced by the database script | 6 |
| Template files you never changed | 3,399 |

That last number is the point. Out of almost 3,500 files, 85 needed more than a copy, and nine needed a person.

### What the Port Rewrites

The files it carries are rewritten by about fifty rules. Some examples:

- `System.Data.Entity` becomes `Microsoft.EntityFrameworkCore`, `IDbSet<T>` becomes `DbSet<T>`, and `DbModelBuilder` becomes `ModelBuilder`.
- `HttpPostedFileBase` becomes `IFormFile`, with `.Length` and `.OpenReadStream()`.
- `Json(x, JsonRequestBehavior.AllowGet)` becomes `Json(x)`, `HttpNotFound()` becomes `NotFound()`, and controllers in an area get the `[Area]` attribute that ASP.NET Core needs.
- Settings you added to `Web.config` move to `appsettings.json`, and the packages you added move to the project files.
- `[AutoMap]` attributes become registrations in `CustomDtoMapper.cs`.

About twenty other patterns are only listed, with file and line, because they have no one-to-one counterpart: the EF6 fluent API (`HasRequired`, `WillCascadeOnDelete`), `Database.SqlQuery`, OWIN code, child actions and Excel exporters on EPPlus. The ported project does not have to build yet.

### The Conflicts

Nine files of Acme.PhoneBook had lines that both sides changed. In this one, the project had its own sender address, and the ASP.NET Core release passes a new `tenantId` argument:

![A conflict of the port: the project's own email address on one side, the new tenantId argument of ASP.NET Zero on the other](/Images/Blog/legacy-migration-04-conflicts.png)

You want both. Take the ASP.NET Zero side and put your address back into it. That is the rule for almost every conflict of a port: the new platform decides the structure, and your change is carried into it. An AI assistant can propose all of them at once, and nothing is written until you accept each proposal.

## Step 2: Upgrade to the Current Release

After the port, the project is an ordinary ASP.NET Core project on 11.4.0, and it takes the normal upgrade to the current release. Crossing that many releases in one go leaves more to decide than a usual upgrade. In our test project with the most changes, the upgrade to 16.0.0 merged 23 of 30 changed files without a conflict and left seven for a person.

This is also the moment for the Excel exporters. EPPlus needs a commercial license since version 5, so ASP.NET Zero moved to MiniExcel. The upgrade offers to rewrite exporters of the usual shape on the new base class. Importers are yours to rewrite.

## Step 3: Rebuild the AngularJS Pages

The pages of the template already exist in the new Angular app. What is left are the pages you added and the template pages you changed. For Acme.PhoneBook, that was five: two of its own, and three template pages with changes.

![Five AngularJS pages left to rebuild, each with the place it gets in the Angular app](/Images/Blog/legacy-migration-05-angularjs-pages.png)

For each page, an AI assistant of your choice gets the AngularJS controller, view and dialogs, the C# services and DTOs the page calls, the generated TypeScript client, and a template page of the same kind in both frameworks as an example. It proposes the Angular component, its route and its menu entry.

A few details matter more than the prompt:

- **Nothing is sent before you agree,** once for the project. The files go to the assistant you pick, Claude Code or Codex CLI, under your own account. Values that look like secrets are replaced before anything leaves your machine.
- **The assistant can not touch your project.** It runs in an empty folder outside it and only answers. Power Tools writes the files after you accept them.
- **A proposal is checked before you can accept it.** A file outside the page's folder, a `$scope` or an `ng-repeat` left in the code, or unbalanced tags block the **Accept** button. These checks do not build the project. In the UI, the Angular app is built after the pages are accepted, and what fails is listed.

We asked Claude Code for the `person-groups` page. Before sending anything, Power Tools rewrote the module's EPPlus exporter, built the solution and generated the service proxies, which took 140 seconds. The answer came two minutes later: four new files and three changed ones, and every check passed. It used the names of the generated client and the length limits of the C# constants.

Then `ng build` stopped, but not on the new page. The template's users page did not pass a `Department` field that the project had added on the server. That page was one of the four still waiting to be rebuilt. With the field passed by hand, the whole app built.

That is one page with a live assistant, not a statistic. Read every proposal as you would read a pull request from a new colleague, and open every page in the browser.

You can also rebuild a page yourself. A plain list-and-edit page can be generated from the entity class by Power Tools. For everything else, this table covers most of the translation:

| AngularJS | Angular in ASP.NET Zero 16 |
|---|---|
| `abp.services.app.person` | `PersonServiceProxy`, taken with `inject()` |
| `.then(function (result) { result.data … })` | `.subscribe((result) => …)`, without `.data` |
| A state in `app.js` | A route with `data: { permission: '…' }` |
| `app.localize('Key')` | `this.l('Key')`, or the `localize` pipe |
| `$uibModal.open(…)` | A modal component, opened with `show()` |
| `ui-grid` | `nz-table` |
| `ng-model` in a form | [Signal Forms](https://docs.aspnetzero.com/aspnet-core-angular/latest/Migrating-To-Signal-Forms-Angular) |

## Step 4: Bring the Database Along

EF6 and EF Core describe the same tables differently. Keys and indexes have other names, and EF Core keeps its own migration history. Power Tools reads the old schema from your last EF6 migration and the new one from your EF Core model, and writes a SQL script for the difference:

![The database script for Acme.PhoneBook: from 39 tables to 101, with 62 new tables and 67 migrations recorded as applied](/Images/Blog/legacy-migration-06-database.png)

The script deletes no rows and drops no table or column. A change that could lose a value, such as a shorter column, is never made silently: it is left for you to review. Everything runs in one transaction, and every statement checks first whether it is still needed.

We ran it on a copy of the test database. It ran twice, and the second run changed nothing. The check that compares the database with the model found no difference, EF Core saw no pending change, and the old administrator signed in with the old password.

## What to Check Before You Go Live

The build and the tests are only the start. On a copy of the real database:

- Sign in as the host administrator, as a tenant administrator and as an ordinary user.
- Open **every page of your own** and save something on each.
- Run your exports, imports and background jobs, send an email, and upload a file.
- Check the other programs that call your API. Since ASP.NET Zero 14, the tenant is read from the `Abp-TenantId` header, and no longer from `Abp.TenantId`.
- Run the script on **every tenant database**, not only on the main one.

On the day itself, stop the old application, take a last backup, run the script and start the new application. Your users sign in with the passwords they already have.

## What It Does Not Do

- **No database script for anything but SQL Server.** Your code is carried over whatever the database is. Move the schema with your own tools.
- **No automatic pages for jQuery.** A jQuery project is ported to ASP.NET Core MVC, and its pages are carried as files. Tables built with jTable and old jQuery plugins stay empty until you rebuild them with DataTables.
- **No layout.** `app.js`, the layout, shared directives and your styles are listed, not converted.
- **No side-by-side run.** The port is a branch that replaces the old solution. Old and new do not run together.
- **No releases before 2.2.2** without help: for those, you give the clean templates yourself.

Every step works on a git branch behind a backup tag. `aspnetzero-powertools upgrade rollback --yes` undoes the last step, and running it again goes back further, until the MVC 5 solution is back. Without `--yes`, the command only shows what it would undo.

A rollback discards your uncommitted changes. If you made commits of your own after the backup, such as resolved conflicts, it lists them and stops. Add `--force` only if you want to lose them too.

## When Something Else Is the Better Choice

- **Your application is small, or you want to redesign it anyway:** start from the current template and carry the business logic over by hand. A port keeps what you have, including what you do not like.
- **Your application did not start from ASP.NET Zero:** there is no clean template to compare with, so most files are yours. Look at Microsoft's [incremental migration](https://learn.microsoft.com/en-us/aspnet/core/migration/fx-to-core/) and at [ngUpgrade](https://angular.dev/reference/upgrade).
- **The application can not stop, not even for an hour:** you need old and new side by side, which means the step-by-step way.

Whichever you choose, delete the unused pages first and write the list of who tests what. Both cost an afternoon, and both make every other step smaller.

## Learn More

- [Migrating from ASP.NET MVC 5.x & AngularJS](https://docs.aspnetzero.com/aspnet-core-angular/latest/Migrating-From-AspNet-Mvc-5-And-AngularJS): Every step, every command and the troubleshooting.
- [Upgrading with Power Tools](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Upgrade): The upgrade that follows the port.
- [Upgrade Your ASP.NET Zero Project with Power Tools](https://aspnetzero.com/blog/upgrade-your-aspnet-zero-project-with-power-tools): How the three-way merge keeps your changes.
- [Port from EF6 to EF Core](https://learn.microsoft.com/en-us/ef/efcore-and-ef6/porting/): What changes between the two in your own code.
