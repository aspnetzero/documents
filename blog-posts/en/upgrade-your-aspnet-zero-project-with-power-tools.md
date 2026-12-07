**Title:** Upgrade Your ASP.NET Zero Project with Power Tools
**Description:** Power Tools can now upgrade a customized ASP.NET Zero project to the latest release. Learn what the upgrade does, how its three-way merge keeps your changes, and how to upgrade step by step in the Power Tools UI or from the command line.

# Upgrade Your ASP.NET Zero Project with Power Tools

ASP.NET Zero is a starting point, not a black box. You get the full source code, and you change it to build your own application. That is one of its biggest strengths, but it also makes one task harder: **moving to a new ASP.NET Zero release**.

A new release changes hundreds or thousands of files, and many of them are files you have customized too. Until now, upgrading meant downloading the new version, comparing it with your project and merging the changes by hand, usually with the git-based approach described in the [Version Updating](https://docs.aspnetzero.com/aspnet-core-angular/latest/Version-Updating) document. That works, but it takes time, and it is easy to miss a change.

Starting with [ASP.NET Zero v16.0](https://aspnetzero.com/blog/introducing-asp.net-zero-v16.0), **Power Tools upgrades your project for you**. In this post, we look at what the upgrade does, why it is safe to try, and how to use it step by step.

![Power Tools upgrade analysis](/Images/Blog/power-tools-upgrade-04-analyze.png)

## What Is the Upgrade?

The upgrade is part of the **ASP.NET Zero Power Tools** global tool. It moves a customized ASP.NET Zero project to the latest release that your license covers, while keeping your changes.

- It has its own **Upgrade** page in the Power Tools web UI, and its own commands under `aspnetzero-powertools upgrade`. Both do the same work and write the same files, so you can switch between them at any point.
- It works with **Angular, React and MVC** projects, including single-solution projects.
- It upgrades projects from **v6.9 and later**. Each release has a migration pack, and the packs are chained, so an older project is taken through every release in between in a single run.
- It runs entirely **on your machine**.

## How It Works: A Three-Way Merge

The upgrade compares three folders:

| | Folder | What it is |
|---|---|---|
| **A** | Base template | The clean ASP.NET Zero download your project started from, for example 15.5.0 |
| **B** | Your project | Your customized project |
| **C** | Target template | The clean download of the release you are moving to, for example 16.0.0 |

Your changes are the difference between **B** and **A**, and ASP.NET Zero's changes are the difference between **C** and **A**. Knowing both, the upgrade can tell three kinds of files apart:

- **Files that only ASP.NET Zero changed** are updated automatically.
- **Files that only you changed** are left alone.
- **Files that you both changed** are merged. Where your edits and the template's edits touch different lines, they are combined. Where they touch the same lines, the file is handed back to you with conflict markers.

You do not need to download **A** and **C** yourself. Power Tools downloads both clean templates with your license, named after your project, and caches them on your machine.

Some files are never merged automatically, even when a merge would succeed: EF Core migrations, `DbContext` classes, authentication and authorization code, and module wiring. A wrong merge in these files can break your application in ways that are hard to notice, so they are always handed back to you.

The upgrade goes beyond files, too. **Migration rules** describe what each release changed, such as renamed APIs, new settings and removed packages. Some rules are applied with the file changes, and **semantic rules** check and rewrite your own C# code after the upgrade, for example moved namespaces and renamed types.

## Why It Is Safe to Try

The upgrade is designed so that you can try it without risk:

- **Read-only until you apply:** The analysis, the plan and every dry run change nothing.
- **A separate branch:** Changes are applied on a new git branch, `zero-upgrade/<from>-to-<to>`, behind a backup tag named `zero-upgrade-backup-<timestamp>`. A single click or command rolls everything back.
- **Your code stays with you:** Your source code never leaves your machine. To download the clean templates, Power Tools sends aspnetzero.com only your license key and a few facts about your project: its name, UI type and version.
- **Nothing hidden:** The upgrade writes its reports to a `.zeroupgrade` folder in your project. It never commits that folder.

## Before You Start

Check these before your first run:

- The **.NET 10 SDK** is installed. Power Tools needs it. The upgrade also checks the tools that the new release needs, such as the .NET 11 SDK for v16.0.
- **git** is installed, and your project is a **git repository**.
- Your **working tree is clean**. Commit or stash everything first, because the upgrade refuses to apply changes on top of uncommitted work.
- You have your **ASP.NET Zero license key**. This is the NuGet API key of your aspnetzero.com account, and it is also the part of your `NuGet.Config` feed URL that reads `nuget.aspnetzero.com/<key>/v3/index.json`.
- Your project **builds** on this machine.

Then install Power Tools, or update it if you already have it. Run the command in the folder that holds your project's `NuGet.Config`, so that the ASP.NET Zero feed is used:

```bash
dotnet tool install -g AspNetZero.PowerTools
# or, if Power Tools is already installed
dotnet tool update -g AspNetZero.PowerTools
```

The upgrade is part of the global tool only. It is not included in the Visual Studio extension.

## Upgrading in the Power Tools UI

The screenshots below come from a real run on **Acme.Helpdesk**, a customized Angular project upgraded from v15.4 to v15.5. The steps are the same for every release, including v16.0.

Open a terminal in your project folder and run:

```bash
aspnetzero-powertools upgrade
```

Power Tools opens in your browser on the **Upgrade** page. If Power Tools is already open, click **Upgrade** in the sidebar. Power Tools also tells you when an upgrade is available: when your license covers a newer release than your project's, the header shows a badge such as **v15.5.0 available**.

![Power Tools with the release badge in its header](/Images/Blog/power-tools-upgrade-00-power-tools.png)

The upgrade page guides you through ten steps. The rail on the left shows your progress, and the console at the bottom shows the live log of whatever is running.

### Step 1: License

If your project's `NuGet.Config` contains your license key, Power Tools signs you in with it. Otherwise, paste your license key and click **Sign in**. A card then shows your current version, the version you will upgrade to, and a button that downloads both clean templates.

![The License step](/Images/Blog/power-tools-upgrade-01-license.png)

### Step 2: Templates

This step chooses the two clean templates. You can download them with your license, or point at folders that you already have. Check that **Version to use as the baseline** is the release your project was originally generated from. It is detected from your project, so you only need to change it if the detection is wrong.

![The Templates step](/Images/Blog/power-tools-upgrade-02-templates.png)

### Step 3: Prerequisites

This step lists the tools that the **upgraded** project needs, such as the .NET SDK, Node.js, the package manager, `dotnet-ef` and git, next to the versions installed on your machine. If something is missing, click **Install** on its row. The row shows the exact command before you run it. Node.js is never replaced: a new version is installed next to your existing one and used only by the upgrade.

![The Prerequisites step](/Images/Blog/power-tools-upgrade-03-prerequisites.png)

> **Tip:** Before you apply anything, open the **Validate** step, select **Save as the baseline** and click **Run validation**. After the upgrade, Validate compares the build and tests with this baseline and tells you exactly which warnings and errors the upgrade added.

### Step 4: Analyze

Click **Run the analysis**. The upgrade compares the three folders and shows a **readiness score** between 0 and 100, together with the reasons that cost points:

| Score | Meaning |
|---|---|
| 90–100 | Ready to upgrade |
| 75–89 | Low, controlled intervention required |
| 50–74 | Moderate manual work required |
| below 50 | High-risk upgrade |

Below the score, you see how many files you changed, how many can be merged automatically, how many need a decision, and how many package versions change. You can see this screen at the top of this post.

The first analysis of a large project takes a few minutes, because it reads three complete source trees. Later runs use a cache and are much faster.

### Step 5: Plan

The plan is the list of things that **Apply** will do. Four switches decide what is automatic: three-way merging of conflicts, replacing Power Tools generated files, updating package versions and following files the template moved. Leave them all on unless you have a reason to change them, then click **Build the plan**.

![The Plan step](/Images/Blog/power-tools-upgrade-05-plan.png)

### Step 6: Rules

This step lists the migration rules of every release between your version and the target. Rules that run with Apply, semantic rules that run after Apply, and items that only you can decide are listed separately. You can turn off any automatic rule for your project.

![The Rules step](/Images/Blog/power-tools-upgrade-06-rules.png)

### Step 7: Review Files

Here you can see exactly what will happen to each file before anything changes. By default, the list shows the files that **need attention**: conflicts, possible renames and files that only you changed. For each file, you can compare **your file with the target**, see **what you changed** in it, or see **what ASP.NET Zero changed** in it. The **Why ASP.NET Zero changed this file** panel lists the changes of the release behind the file.

![The Review files step](/Images/Blog/power-tools-upgrade-07-review-files.png)

### Step 8: Apply

Click **Preview (dry run)** to see the result without changing anything, then click **Apply on a new branch**. A confirmation dialog shows exactly what will happen:

![The Apply confirmation dialog](/Images/Blog/power-tools-upgrade-09-apply-confirm.png)

When Apply finishes, you are on the new `zero-upgrade/<from>-to-<to>` branch. Template changes and package updates are committed, and files that still contain conflict markers are left out of the commit on purpose, so `git status` shows exactly what is left. The **Left for you** list explains every item that the upgrade did not do, and the same list is saved as a checklist in `.zeroupgrade/manual-actions.md`.

![The Apply step after the run](/Images/Blog/power-tools-upgrade-10-apply-done.png)

### Step 9: Resolve

The Resolve step lists the files that still contain conflict markers. For each conflict, you see **your version** and **ASP.NET Zero's version** side by side, and you choose **Yours**, **ASP.NET Zero's** or **Keep both**.

In the example below, the project added a `tickets` route, and ASP.NET Zero added the workflow routes in the same place. **Keep both** is the right choice here.

![The Resolve step](/Images/Blog/power-tools-upgrade-11-resolve.png)

**Settle the ones that are not real disagreements** resolves, in one click, every conflict where both sides are the same, differ only in whitespace, or were changed by one side only. You can also resolve files in your own editor; the list updates either way. When you are done, commit your resolutions with git.

Once the project builds again, go back to the **Rules** step and click **Apply semantic rules**. They update your own C# code for the new release, for example moved namespaces and renamed types, and list the places that you need to fix yourself, such as a changed method signature.

### Step 10: Validate

Finally, select what to run and click **Run validation**. Validate restores and builds the solution, runs the tests, and installs and builds the Angular, React or MVC frontend. It also checks two things that upgrades often break: an EF Core model snapshot that is older than the EF Core packages, and service proxies that are older than the services they call.

If you saved a baseline, the result ends with a comparison of the warnings, errors and tests before and after the upgrade, and a **Clean** or **Regressions** verdict.

![The Validate step](/Images/Blog/power-tools-upgrade-12-validate.png)

### Changed Your Mind? Roll Back

If anything looks wrong, use **Roll back to the last backup** on the Apply step. The dialog shows how many upgrade commits will be undone, and if you made your own commits after the backup tag, it lists them first, because they would be lost too.

![The rollback confirmation dialog](/Images/Blog/power-tools-upgrade-13-rollback.png)

## Upgrading from the Command Line

Prefer the terminal, or want to run the upgrade in a script? Every step is also a command:

```bash
aspnetzero-powertools upgrade inspect                    # what does the upgrade see?
aspnetzero-powertools upgrade login --api-key <key>      # once per machine
aspnetzero-powertools upgrade validate --save-baseline   # record the build before upgrading
aspnetzero-powertools upgrade analyze                    # download templates and compare (read-only)
aspnetzero-powertools upgrade apply                      # dry run
aspnetzero-powertools upgrade apply --execute            # apply on a new branch
# resolve the conflicts, then commit
aspnetzero-powertools upgrade migrate                    # dry run of the semantic rules
aspnetzero-powertools upgrade migrate --execute          # apply them
aspnetzero-powertools upgrade validate --tests           # build and test, compare with the baseline

aspnetzero-powertools upgrade rollback --yes             # undo, if anything looks wrong
```

Commands that change files do nothing without `--execute` (or `--yes` for `rollback`). Without it, they only show what would happen.

`analyze` writes a JSON report, an HTML report that you can open in a browser, and a SARIF file for CI tools that annotate pull requests. Since the UI and the CLI use the same files, you can, for example, analyze in the terminal and resolve the conflicts in the UI.

## Good to Know

- **Upgrades go to the latest release your license covers.** If your license has expired, the upgrade tells you which release it still covers and upgrades to that one.
- **AutoMapper to Mapperly:** ASP.NET Zero replaced AutoMapper with Mapperly in v15.2. If your upgrade crosses that release, your own mappings in `CustomDtoMapper.cs` are converted to Mapperly mappers. If you want to stay on AutoMapper for now, use the `--keep-automapper` option.
- **No license key, or the old version cannot be downloaded?** You can point the upgrade at the two clean templates yourself, with **Skip and point at folders myself** in the UI or with the `-b` and `-t` options in the CLI.
- **Need help?** Run `aspnetzero-powertools upgrade diagnostics` and attach the JSON file it writes to your support request. It contains the shape of the upgrade, such as versions, counts and the plan, but never your code, your license key, or your user and machine names.

## Learn More

- [Upgrading Your Project with Power Tools Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Upgrade)
- [Power Tools Overview](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Overview)
- [Introducing ASP.NET Zero v16.0](https://aspnetzero.com/blog/introducing-asp.net-zero-v16.0)

## Conclusion

Keeping a customized project up to date no longer has to be a long, manual job. The upgrade in Power Tools does the repetitive part for you: it applies ASP.NET Zero's changes, merges the files you both changed, updates your packages and your own code, and hands back only the decisions that really need you. All of this happens on a separate branch, so you can review everything and roll back with a single click.

Update Power Tools, run `aspnetzero-powertools upgrade` in your project folder, and give it a try with ASP.NET Zero v16.0.

For questions, suggestions, or support, feel free to reach us at:
📩 **[info@aspnetzero.com](mailto:info@aspnetzero.com)**
