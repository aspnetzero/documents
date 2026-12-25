# Migrating from ASP.NET MVC 5.x & AngularJS

ASP.NET Zero had a product line before ASP.NET Core: **ASP.NET MVC 5, Web API 2 and Entity Framework 6** on the .NET
Framework, with an **AngularJS** or a **jQuery** user interface. Its last release is **11.4.0**. This guide shows how to
move a project of that line to the current release with
[ASP.NET Zero Power Tools](Power-Tools-Overview.md), keeping your code and your data.

The steps are the same for AngularJS and jQuery projects. Where they differ, the text says so.

The terminal output and the numbers come from real runs on **Acme.PhoneBook**, an AngularJS project going from **11.4.0**
to **16.0.0**. It has a module of its own (people, phones and groups) and changes in about thirty template files. The
screenshots show the same project.

## Contents

1. [How the migration works](#1-how-the-migration-works)
2. [What is supported](#2-what-is-supported)
3. [Before you start](#3-before-you-start)
4. [Step 1: Port the project](#4-step-1-port-the-project)
5. [Step 2: Upgrade to the current release](#5-step-2-upgrade-to-the-current-release)
6. [Step 3: Rebuild your AngularJS pages](#6-step-3-rebuild-your-angularjs-pages)
7. [Step 4: Bring the database along](#7-step-4-bring-the-database-along)
8. [Check the result and go live](#8-check-the-result-and-go-live)
9. [Undo](#9-undo)
10. [All commands in one place](#10-all-commands-in-one-place)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. How the migration works

Until 11.4.0, both product lines shared their release numbers, their ABP version and most of their server code. So a
project on MVC 5.x 11.4.0 first moves to **ASP.NET Core 11.4.0**, where only the platform is different. From there it is
an ordinary ASP.NET Zero project, and takes the same upgrade as any other.

| Step | What happens | Who does it | In the UI | In the CLI |
|---|---|---|---|---|
| 1 | **Port**: your changes are carried onto the ASP.NET Core release of the same number | Power Tools. You settle the conflicts | **Port the project…** | `upgrade port` |
| 2 | **Upgrade**: that project goes to the current release | Power Tools. You settle the conflicts | **Prepare** to **Finish** | `upgrade analyze`, `apply`, `migrate` |
| 3 | **AngularJS pages**: the ones you added or changed are rebuilt in Angular | An AI assistant proposes, you accept. Or you write them | **From MVC 5.x** → AngularJS pages | `upgrade ui-port` |
| 4 | **Database**: your existing database gets the new schema and keeps its data | Power Tools writes a script, you run it | **From MVC 5.x** → Database | `upgrade db-bridge` |

In the CLI column, `upgrade` stands for `aspnetzero-powertools upgrade`. You can switch between the UI and the CLI at any
point, because both read and write the same files.

**What to expect:**

- **Your server code comes along.** Entities, application services, permissions, settings, localization and tests are
  carried over, and the well-known differences between the platforms are rewritten for you.
- **Your AngularJS pages don't convert by themselves.** AngularJS code can't run in Angular. The pages of the template
  are in the new Angular app already, so only **your own** pages and the template pages **you changed** are left to
  rebuild.
- **Your project and your database are safe.** Every step works on a git branch behind a backup tag, and Power Tools
  never changes your database in this migration. You run the script yourself, on a copy first.

---

## 2. What is supported

| | Supported | Otherwise |
|---|---|---|
| **Release** | 2.2.2 to 11.4.0 | For an older one, [give the clean templates yourself](#the-license-cannot-download-the-release) |
| **User interface** | AngularJS → **Angular**, jQuery (Mpa) → **ASP.NET Core MVC** | You can choose the other one, but then your own pages are only listed, not carried |
| **Database** | The script is for **SQL Server** | Your code is carried whatever the database is. Move the schema with your own tools |
| **License** | One that can download the release your project started from, and the current one | [Give the clean templates yourself](#the-license-cannot-download-the-release) |

> **Angular or MVC?** Choose the one closest to what you have. Both are part of every ASP.NET Zero license. With many
> pages of your own in AngularJS, Angular is the only choice that brings them along.

---

## 3. Before you start

- [ ] Read [How the upgrade works](Power-Tools-Upgrade.md#1-how-the-upgrade-works) once. Step 2 is that upgrade, and
      the port uses the same ideas.
- [ ] The **.NET 10 SDK** and **git** are installed, and your project is a git repository with **nothing uncommitted**.
      The SDK and the Node.js version the new release needs are checked later, in **Prepare**.
- [ ] You have your **ASP.NET Zero license key**.
- [ ] You have a **backup of your database**, and a server where you can restore it under another name.
- [ ] Nobody else changes the project while you work on it, or their branches are merged first. The port moves nearly
      every file, so a branch that starts before it is hard to merge after it.
- [ ] Optional, for the conflicts and the AngularJS pages: the command line of **Claude Code**, **Codex CLI** or
      **Cursor CLI**, signed in with your own account.

Install Power Tools, or update it if you have it:

```powershell
cd D:\Projects\Acme.PhoneBook
dotnet tool install -g AspNetZero.PowerTools     # the first time
dotnet tool update -g AspNetZero.PowerTools      # if you have it already
aspnetzero-powertools upgrade port --help        # is this version new enough?
```

If the last command doesn't describe the port, your version is too old. If the package isn't found, see
[Install](Power-Tools-Upgrade.md#3-install).

---

## 4. Step 1: Port the project

### Preview it

Open the upgrade page **from your project's folder**. No Power Tools setup is needed before it:

```powershell
cd D:\Projects\Acme.PhoneBook
aspnetzero-powertools upgrade
```

Power Tools sees that the project is on the old line and opens **Port to ASP.NET Zero Core**:

![The port page of an ASP.NET MVC 5.x project](images/mvc5-migration-01-port.png)

1. **License.** Sign in with your license key if you aren't signed in yet.
2. **How to port it.** Keep the suggested UI, and check **Version your project started from**. Your changes are measured
   against that release, so correct it if you have merged a newer release into your project since.
3. Click **Preview the port**. The first download of a release takes a few minutes.

The preview builds the ported project in a folder of its own, `.zeroupgrade/port/staging`. **Your project isn't touched.**

![The preview: what is carried, merged and left for you](images/mvc5-migration-02-preview.png)

The same in a terminal:

```powershell
aspnetzero-powertools upgrade port
```

```
Project:  Acme.PhoneBook, ASP.NET MVC 5.x & AngularJS 1.x 11.4.0
Carried onto: ASP.NET Core & Angular
...
Port of MVC 5.x 11.4.0 onto Core 11.4.0 (angular)
  Your files carried over:          27
  Template files you changed:       29 merged, 13 settled automatically, 9 with conflicts
  Placed by rule, to look over:     0
  Template files you deleted:       0
  Platform files (read, not kept):  7
  AngularJS files for the UI port:  16
  Entity Framework 6 migration files: 6 (the database script replaces them)
  Your own projects:                0
  Unchanged template files:         3399
...
Nothing in the project was changed. Look through the ported project above, then run again with --execute
to make the project that ported one, on a new branch after a backup tag.
```

### Run it

Click **Port the project…** and confirm, or run:

```powershell
aspnetzero-powertools upgrade port --execute
```

The ported solution replaces the old one and is committed on a new branch, `zero-upgrade/legacy-11.4.0-to-core-11.4.0`.
The old solution is in git, at the backup tag.

> **Finish the migration on the same machine.** Steps 3 and 4 read a copy of the old solution, which Power Tools keeps in
> `.zeroupgrade/port/legacy`. Git ignores the `.zeroupgrade` folder, so it doesn't reach your colleagues or a new clone. Don't
> delete it until you are done.

### Where your files are now

| ASP.NET MVC 5.x | ASP.NET Core |
|---|---|
| `src/` | `aspnet-core/`, with the Angular app beside it in `angular/` |
| `*.Core` | `*.Core` and `*.Core.Shared` |
| `*.Application` | `*.Application`. DTOs and service interfaces go to `*.Application.Shared` when that project can see the types they use |
| `*.EntityFramework` | `*.EntityFrameworkCore` |
| `*.WebApi` | `*.Web.Core` |
| `*.Web` | `*.Web.Host` with Angular, `*.Web.Mvc` with MVC |
| `*.Web/App` (AngularJS) | `angular/src/app`, in [step 3](#6-step-3-rebuild-your-angularjs-pages) |
| `*.Web/Areas/Mpa` (jQuery) | `*.Web.Mvc/Areas/App`. Scripts and styles go to `wwwroot/view-resources` |
| `Web.config`, `packages.config` | `appsettings.json`, and the `.csproj` files |
| Entity Framework 6 migrations | Replaced by the database script, in [step 4](#7-step-4-bring-the-database-along) |

### What is done for you

- Template files you changed are **merged three ways**. Localization files are merged text by text, so only a text that
  both sides changed is a conflict.
- Safe patterns are **rewritten**: namespaces, `IDbSet`, the result of `DbSet.Add`, `HttpPostedFileBase`,
  `JsonRequestBehavior`, `HttpNotFound()`, `[RoutePrefix]` and others. Controllers in an area get the `[Area]` attribute
  that ASP.NET Core needs.
- In jQuery pages, `Html.IncludeScript` becomes a script tag, and Bootstrap's `data-toggle`, `data-dismiss` and tabs get
  their Bootstrap 5 names.
- Settings you added to `Web.config` go to `appsettings.json`, and your packages go to the project files.
- `[AutoMap]`, `[AutoMapFrom]` and `[AutoMapTo]` mappings are registered in `CustomDtoMapper.cs`. The upgrade then turns
  them into [Mapperly](Migrating-From-AutoMapper-To-Mapperly.md) mappers.

### What is left for you

Some code has no one-to-one counterpart on ASP.NET Core. The preview lists it under **Code that has to change**, with file
and line. You find the list again later under **From MVC 5.x → What the port did**.

| What is listed | What to do |
|---|---|
| **Excel exporters and importers on EPPlus** | Rewrite them **after** the upgrade, on the base class the current release's own exporters use (`MiniExcelExcelExporterBase` in 16.0) |
| `HasRequired`, `HasOptional`, `WillCascadeOnDelete` in your `DbContext` | `HasOne`/`HasMany`, `WithOne`/`WithMany`, `IsRequired` and `OnDelete(DeleteBehavior…)` |
| `Database.SqlQuery<T>`, `ExecuteSqlCommand` | `FromSqlRaw` for entities, `SqlQueryRaw<T>` for single values, `ExecuteSqlRawAsync` for commands |
| `DbFunctions`, `SqlFunctions` | `EF.Functions` |
| `x.MapTo<T>()` | `ObjectMapper.Map<T>(x)` |
| `IHttpActionResult`, `HttpResponseMessage` | `IActionResult` or `ActionResult<T>` |
| Web API controllers without a route | Add `[Route("api/[controller]")]` and `[HttpGet]`, `[HttpPost]`… to keep the addresses your clients use |
| Child actions, `@helper`, `@Scripts.Render` (jQuery pages) | View components, partial views or local functions, and `<script abp-src="…">` |
| jTable tables, and plugins such as bootstrap-select or Jcrop (jQuery pages) | Build the table with DataTables as the template's own lists are. See [jQuery pages](#if-your-user-interface-is-jquery) |
| OWIN code and `Global.asax` | Middleware and services in `Startup.cs` |

A project of your own that is still on the .NET Framework is converted to the new project format. Check that the packages
it uses support .NET.

> **The ported project doesn't have to build yet.** With an EPPlus exporter, for example, it won't until you rewrite the
> exporter. Settle the conflicts below and go on to the upgrade.

### Settle the conflicts of the port

When you and the ASP.NET Core release changed the same lines, the file holds conflict markers. The page lists these files
as **Conflicts of the port**, and the upgrade starts once they are settled.

![Settling a conflict the port left](images/mvc5-migration-03-conflicts.png)

In the example, the project has its own sender address, and the ASP.NET Core release passes a new `tenantId` argument. You
want both: choose **Use ASP.NET Zero's**, and put your address into the file afterwards.

> **A good rule:** the ASP.NET Core side decides the structure, and your change is carried into it.

- Choose **Use yours** (`1`), **Use ASP.NET Zero's** (`2`) or **Keep both** (`3`) for each block, then **Save and next
  file**. You can also edit the file in your own editor. The list follows what is in the file.
- **Resolve with an assistant** lets your AI assistant propose all of them at once. It is told what replaced what between
  the two platforms. You read every proposal, and nothing is written until you accept it. It works as described in
  [Let an AI assistant propose the resolutions](Power-Tools-Upgrade.md#let-an-ai-assistant-propose-the-resolutions).
- When no file is left, click **Commit what you resolved**.

---

## 5. Step 2: Upgrade to the current release

**Stay on the branch the port made.** The project is an ordinary ASP.NET Core one now, and the page shows the phases of the
normal upgrade. Follow [Upgrading in the UI](Power-Tools-Upgrade.md#5-upgrading-in-the-ui) or
[Upgrading with the CLI](Power-Tools-Upgrade.md#6-upgrading-with-the-cli) up to and including **Finish**.

The clean templates are chosen for you: the ASP.NET Core release you were ported onto, and the current one.

Three things are particular to a project that comes from the old line:

- **It crosses many releases at once.** Expect more conflicts and more manual steps than in a usual upgrade. The release
  notes between the two versions are in the [change logs](Change-Logs.md).
- **This is the moment for the EPPlus exporters.** Rewrite them once, on the base class of the release you arrive at.
- **There is one more phase, From MVC 5.x**, between **Finish** and **Verify**. It holds steps 3 and 4, and leaves out what
  you have none of. A project without AngularJS pages of its own goes straight to the database.

---

## 6. Step 3: Rebuild your AngularJS pages

Open **From MVC 5.x → AngularJS pages**. It lists the pages you added and the template pages you changed, each with the place
it gets in the Angular app.

![The AngularJS pages that are left to rebuild](images/mvc5-migration-04-angularjs-pages.png)

In a terminal:

```powershell
aspnetzero-powertools upgrade ui-port list
```

```
person-groups                new page         not asked
    tenant/views/personGroups -> angular/src/app/main/person-groups
    no service proxy yet: PersonGroupServiceProxy
phonebook                    new page         not asked
    tenant/views/phonebook -> angular/src/app/main/phonebook
    no service proxy yet: PersonServiceProxy
dashboard                    carry a change   not asked
    tenant/views/dashboard -> angular/src/app/main/dashboard
    no service proxy yet: PersonServiceProxy
tenants                      carry a change   not asked
    host/views/tenants -> angular/src/app/admin/tenants
users                        carry a change   not asked
    common/views/users -> angular/src/app/admin/users

AngularJS files changed outside any page (carry these by hand: layout, app.js, styles):
  Acme.PhoneBook.Web/App/Startup/AppNavigationProvider.cs
  Acme.PhoneBook.Web/App/app.js
  Acme.PhoneBook.Web/App_Start/Navigation/PageNames.cs
```

**Regenerate the service proxies first.** A page that calls `PersonServiceProxy` doesn't compile before that class is
generated from your server code. When one is missing, the page says so and offers **Regenerate the service proxies**. The
solution has to build for it.

There are three ways to rebuild a page. You can mix them.

### With an AI assistant

The assistant gets your AngularJS controller, view and dialogs, the C# services and DTOs the page calls, and a template page
of the same kind in both frameworks as the example. It proposes the Angular component, its route and its menu entry.

1. Agree once for the project. Until you do, nothing is sent. The files go to the assistant you pick, under your own
   account with its vendor.
2. Click **Ask … for N pages**, or open one page and ask for it alone. You can add a note, such as *list the phones inside
   the row, not in a modal*.
3. Open each proposal and read its files. A failed check blocks **Accept**.
4. Click **Accept and next**, **Reject**, or **Ask … again** with a note about what to change.

In a terminal:

```powershell
aspnetzero-powertools upgrade ui-port run --agent claude --allow-assistant   # or codex, cursor
aspnetzero-powertools upgrade ui-port show phonebook      # read the proposal (--content prints the files)
aspnetzero-powertools upgrade ui-port accept phonebook    # write it into the project
```

`--allow-assistant` is your agreement to send the pages, and is needed once per project. To use an assistant that is open
already, run `ui-port handoff`. It writes the task to files and gives you one line to paste. `ui-port import` brings the
answers back for the same checks and review.

### With the Power Tools generator

Is it a plain page that lists and edits one entity? Power Tools can generate it. On the **Entities** page choose **Import
from C#**, pick your entity class, and leave **Keep my entity class** on so that your class isn't overwritten. The generated
code replaces nothing you have until you review it in git.

### By hand

Use a page of the new Angular app that looks like yours as the model, such as `admin/languages` or `admin/users`. This is
what the parts of an AngularJS page become in a 16.0 project:

| AngularJS | Angular |
|---|---|
| `App/tenant/views/<page>/index.js` and `index.cshtml` | `angular/src/app/main/<page>/<page>.component.ts` and `.html`. Host pages go to `admin/` |
| A state in `app.js` | A route in `app.routes.ts`, with `data: { permission: '…' }` |
| A menu item in `AppNavigationProvider.cs` | An `AppMenuItem` in `app-navigation.service.ts` |
| `abp.services.app.person` | `PersonServiceProxy`, taken with `inject()` |
| `.then(function (result) { result.data … })` | `.subscribe((result) => …)`. The result is the DTO itself, without `.data` |
| `app.localize('Key')`, `@L("Key")` | `this.l('Key')` in the class, the `localize` pipe in the template |
| `abp.auth.hasPermission('X')` | `this.isGranted('X')` in the class, the `permission` pipe in the template |
| `abp.message.confirm`, `abp.notify.success` | `this.message.confirm`, `this.notify.success` |
| `$uibModal.open(…)` | A modal component, opened with `show()` |
| `ui-grid` | `nz-table` |
| `ng-model` in a form | [Signal Forms](Migrating-To-Signal-Forms-Angular.md): `[formField]` |

### Not now?

Click **Leave them for later**. The upgrade can be completed without the pages, and they stay on the list. Use it for pages
you rebuilt by hand too: the list doesn't know about those.

The files under **Not part of any page** (`app.js`, the layout, shared directives, styles) are yours to look through. Nothing
is proposed for them.

### If your user interface is jQuery

Your pages are in `*.Web.Mvc/Areas/App` already, and there is no step 3. A build doesn't show what a page is missing, so open
**each of your own pages once** with the browser's console open:

- **An empty table and a script error** mean the page uses jTable or another plugin that the new release doesn't have. Build
  the table with DataTables, as the template's own lists are.
- **A page that works but looks plain** uses classes of the old theme, such as `portlet` or `col-xs-6`. Use the cards and
  columns of the template's own pages.

---

## 7. Step 4: Bring the database along

Your database stays. Power Tools writes a SQL script that adds what the new release needs and gives keys and indexes their
Entity Framework Core names. The script **deletes no rows, and drops no table or column**. It runs in one transaction, so an
error undoes all of it, and it can be run again.

**Upgrade first.** The script brings the database to the schema your project has now, so write it when the project is on the
current release. Then one script goes all the way.

### Prepare the script

Open **From MVC 5.x → Database** and click **Prepare the script**.

![The database script, with what it will do](images/mvc5-migration-05-database.png)

If you have tables of your own, Power Tools first adds a migration named `LegacyBaseline`. It changes nothing in the database.
It only records the tables you already have, so that your next migration holds just what you change from then on. The solution
has to build for it. Commit the migration with your project.

In a terminal:

```powershell
aspnetzero-powertools upgrade db-bridge baseline     # only with tables of your own
aspnetzero-powertools upgrade db-bridge generate     # writes .zeroupgrade/db-bridge/bridge.sql
```

```
EF6 schema:     .zeroupgrade/port/legacy/Acme.PhoneBook.EntityFramework/Migrations/202612171407513_Added_Department_And_SupportEmail.resx (39 tables)
EF Core schema: aspnet-core\src\Acme.PhoneBook.EntityFrameworkCore\Migrations\PhoneBookDbContextModelSnapshot.cs (101 tables, EF Core 11.0.0)

The script:
  renames          101  (EF6 key and index names to EF Core's)
  new tables       62
  new columns      31
  column changes   61  (only ones that keep every value)
  indexes          187 created, 51 dropped, 35 created only where missing
  foreign keys     21 added, 0 dropped
  migrations       67 recorded as applied in __EFMigrationsHistory
```

Read the rest of the output too. It names what the script **left for you to review**, and migrations that **also change rows**:
the script records those as applied without running them, so check whether your data needs what they do.

- **Was the database changed by hand?** The old schema is read from your last Entity Framework 6 migration. If somebody
  changed the database outside migrations, let the tool read the database itself: **Read the old schema from a database
  instead**, or `db-bridge generate --legacy-connection "…"`. It only runs SELECTs.
- **Added a migration since?** Prepare the script again, so that it records that one too.
- **No data to keep?** Click **Start with a new database**. The Migrator then creates it as for a new project.

### Run it on a copy

1. Back the database up, and restore the backup **under another name**.
2. Run the script on that copy, in SQL Server Management Studio or with `sqlcmd`:

   ```powershell
   sqlcmd -S <server> -d <copy> -E -b -I -i ".zeroupgrade/db-bridge/bridge.sql"
   ```

   SQL Server prints a caution for each renamed key and index. That is expected. The last line has to be
   `The database bridge ran to the end.`

3. Let Power Tools compare the copy with your project, with **Check the database** or in a terminal. This only reads:

   ```powershell
   aspnetzero-powertools upgrade db-bridge verify --connection "Server=…;Database=<copy>;Trusted_Connection=True;TrustServerCertificate=True"
   ```

   ```
   EF Core schema: aspnet-core\src\Acme.PhoneBook.EntityFrameworkCore\Migrations\PhoneBookDbContextModelSnapshot.cs (101 tables, 67 migrations)
   Database:       103 tables, 67 EF Core migrations recorded, EF6 history kept

   Warnings (2): EF Core works, a later migration may not
     AbpFeatures: column Discriminator is nvarchar(128), the model says nvarchar(21) (wider: values fit)
     AbpPermissions: column Discriminator is nvarchar(128), the model says nvarchar(21) (wider: values fit)
   ```

   Warnings like these two are fine. **Errors** are differences the application would run into.

4. Point the connection string in `appsettings.json` at the copy, start the application, and sign in with a user you know.
   **Existing passwords keep working.**

> **Tenants with a database of their own?** Those databases have the same schema, so they need the script too. Run it on a copy
> of each one, and check each one.

---

## 8. Check the result and go live

Run **Verify**, with **Frontend** ticked: it builds the solution and the Angular app, and starts the application once. See
[Phase 5: Verify](Power-Tools-Upgrade.md#phase-5-verify). Then go through the application yourself, on the copy of the
database:

- [ ] Sign in as the host administrator, as a tenant administrator and as an ordinary user.
- [ ] Open **every page of your own**, and save something on each. A page that compiles can still behave differently.
- [ ] Check that your own permissions, settings and features are there with the values they had.
- [ ] Run your exports, your imports and your background jobs.
- [ ] Send an email, and upload and download a file.
- [ ] Check the **other programs that call your API**. The tenant is read from the `Abp-TenantId` header since ASP.NET Zero 14,
      and no longer from `Abp.TenantId`. The addresses of your own Web API controllers depend on their `[Route]`.

**On the day you go live:**

1. Merge the upgrade branch into your main branch, and publish it to a server that has the new .NET runtime. Try it there with
   the copy of the database.
2. Stop the old application, so that nothing is written any more, and take a **last backup**.
3. Run `bridge.sql` on the real database, and on each tenant database. Check each one with `db-bridge verify`.
4. Point the new application at the real database and start it. Your users sign in again, with the passwords they have.

Keep the last backup and the old application until you are sure. To go back, restore the backup: the old application doesn't
work with the new schema.

---

## 9. Undo

Every step has its own backup tag. Use **Actions → Roll back to the backup…**, or:

```powershell
aspnetzero-powertools upgrade rollback          # shows what would be undone
aspnetzero-powertools upgrade rollback --yes    # does it
```

The first rollback undoes the last step, such as the upgrade. Rolling back again goes one step further, until the port is undone
and the MVC 5.x solution is back.

Uncommitted changes are always discarded. **Commits you made yourself** after the backup tag, such as resolved conflicts, are
lost too. Power Tools lists them first, and the command line asks for `--force` as well.

A rollback doesn't touch a database. If you ran the script on a copy, throw the copy away.

> Files that your `.gitignore` excludes stay in the old `src/` folder the whole time, because git couldn't bring them back.
> Delete what is left there when the migration is finished.

---

## 10. All commands in one place

```powershell
cd D:\Projects\Acme.PhoneBook

aspnetzero-powertools upgrade login --api-key <key>          # once per machine

# 1. Port
aspnetzero-powertools upgrade port                           # preview
aspnetzero-powertools upgrade port --execute                 # on a new branch
#    resolve the conflicts, then: git add -A, git commit

# 2. Upgrade
aspnetzero-powertools upgrade analyze
aspnetzero-powertools upgrade apply                          # dry run
aspnetzero-powertools upgrade apply --execute
#    resolve the conflicts, then: git add -A, git commit
aspnetzero-powertools upgrade migrate --execute              # update your own C# code

# 3. AngularJS pages (refresh the service proxies first)
aspnetzero-powertools upgrade ui-port list
aspnetzero-powertools upgrade ui-port run --agent claude --allow-assistant
aspnetzero-powertools upgrade ui-port show <page>
aspnetzero-powertools upgrade ui-port accept <page>          # or reject <page>

# 4. Database
aspnetzero-powertools upgrade db-bridge baseline             # only with tables of your own
aspnetzero-powertools upgrade db-bridge generate
aspnetzero-powertools upgrade db-bridge verify --connection "<connection string of the copy>"

# Check
aspnetzero-powertools upgrade validate --tests
```

**Options of `port` you may need:**

| Option | When |
|---|---|
| `--from 8.9.0` | The detected version isn't the one your project started from |
| `--to angular`, `--to mvc` | You want the other user interface |
| `--type spa`, `--type mpa` | The project holds both the AngularJS app and the jQuery pages. Say which one it was downloaded with |
| `-b <folder>` and `-c <folder>` | You have the clean templates yourself: the MVC 5.x one and the ASP.NET Core one. Give both |
| `--refresh-templates` | Download the clean templates again |

---

## 11. Troubleshooting

### The license cannot download the release

Your changes are measured against the clean download of the release your project started from. If your license doesn't cover
it, or the release is older than 2.2.2, look for the original download: it is often the first commit of the repository. You
also need the ASP.NET Core download of the same number, made with the same project name. Then give both:

```powershell
aspnetzero-powertools upgrade port -b D:\Templates\PhoneBook-mvc5 -c D:\Templates\PhoneBook-core
```

If you can't find them, write to [info@aspnetzero.com](mailto:info@aspnetzero.com).

### The number of changed files is far too high

The version is probably wrong. Set **Version your project started from** (`--from`) to the release you generated the project
from, or last merged with, and preview again.

### The ported project doesn't build

It doesn't have to before the upgrade. If you want to run it in between, remember that:

- EPPlus exporters don't compile until you rewrite them.
- It targets the .NET version of its release, for example .NET 6 for 11.4.0. You need that runtime to start it.
- *The following scoped css bundles do not have matching endpoints* comes from building an 11.4.0 web project with the .NET 11
  SDK. A clean 11.4.0 project shows it too. It is gone after the upgrade.

### A page of mine answers 404

On ASP.NET Core, a controller in an area needs `[Area("App")]`, and a Web API controller needs a `[Route]`. The port adds the
area. The routes of your API controllers are in its list of code to change.

### The Angular build says a service or a property does not exist

`service-proxies.ts` is older than your server code. Use **Regenerate the service proxies** in **Verify**.

### I accepted a page and I'm not happy with it

Undo its files in git. The page then waits on the list again, and you can ask for another proposal with a note about what to
change.

### The check of the database reports errors

See whether the script ran to the end on **this** database. If it did, the old database was probably changed outside
migrations: write the script again with `--legacy-connection`, and run it on a fresh copy.

### My problem isn't here

The [troubleshooting section of the upgrade guide](Power-Tools-Upgrade.md#8-troubleshooting) covers sign-in, downloads, git and
the AI assistant. For support, run `aspnetzero-powertools upgrade diagnostics` and attach the file it writes. It doesn't contain
your code, your license key, or your user and machine names.

---

## See also

- [Upgrading Your Project with Power Tools](Power-Tools-Upgrade.md)
- [Migrating from AutoMapper to Mapperly](Migrating-From-AutoMapper-To-Mapperly.md)
- [Migrating to Signal Forms](Migrating-To-Signal-Forms-Angular.md)
- [Documents of the ASP.NET MVC 5.x line](Old-Project-Type-Info.md)
