**Title:** Upgrade Your ASP.NET Zero Project with Power Tools
**Description:** Power Tools can now upgrade a customized ASP.NET Zero project to the latest release. Learn what the upgrade does, how its three-way merge keeps your changes, how an optional AI assistant can propose the merges, and how to upgrade step by step in the Power Tools UI or from the command line.

# Upgrade Your ASP.NET Zero Project with Power Tools

ASP.NET Zero is a starting point, not a black box. You get the full source code, and you change it to build your own application. That is one of its biggest strengths, but it also makes one task harder: **moving to a new ASP.NET Zero release**.

A new release changes hundreds or thousands of files, and many of them are files you have customized too. Until now, upgrading meant downloading the new version, comparing it with your project and merging the changes by hand, usually with the git-based approach in the [Version Updating](https://docs.aspnetzero.com/aspnet-core-angular/latest/Version-Updating) document. That works, but it takes time, and it is easy to miss a change.

Starting with [ASP.NET Zero v16.0](https://aspnetzero.com/blog/introducing-asp.net-zero-v16.0), **Power Tools upgrades your project for you**. In this post, we look at what the upgrade does, why it is safe to try, and how to use it step by step.

![The upgrade summary in Power Tools](/Images/Blog/power-tools-upgrade-04-analyze.png)

## What Is the Upgrade?

The upgrade is part of the **ASP.NET Zero Power Tools** global tool. It moves a customized ASP.NET Zero project to the latest release that your license covers, and keeps your changes.

- It has its own **Upgrade** page in the Power Tools web UI, and its own commands under `aspnetzero-powertools upgrade`. Both do the same work and write the same files, so you can switch between them at any point.
- It works with **Angular, React and MVC** projects, including single-solution projects.
- It upgrades projects from **v6.9 and later**. Each release has a migration pack, and the packs are chained, so an older project goes through every release in between in a single run.
- It runs **on your machine**.

## How It Works: A Three-Way Merge

The upgrade compares three folders:

| | Folder | What it is |
|---|---|---|
| **A** | Base template | The clean ASP.NET Zero download your project started from, for example 15.5.0 |
| **B** | Your project | Your customized project |
| **C** | Target template | The clean download of the release you are moving to, for example 16.0.0 |

Your changes are the difference between **B** and **A**, and ASP.NET Zero's changes are the difference between **C** and **A**. So the upgrade knows what to do with each file:

- **Only ASP.NET Zero changed it:** the file is updated.
- **Only you changed it:** the file is left alone.
- **You both changed it:** the file is merged. Where the two changes overlap, the file is handed back to you with conflict markers.

You do not download **A** and **C** yourself. With your license, Power Tools downloads both clean templates, named after your project, and caches them on your machine.

Some files are never merged automatically, even when a merge would work: EF Core migrations, `DbContext` classes, authentication and authorization code, and module wiring. A wrong merge there can break your application in ways that are hard to notice, so these files are always handed back to you.

The upgrade goes beyond files, too. **Migration rules** describe what each release changed, such as renamed APIs, new settings and removed packages. Some rules run with the file changes, and **semantic rules** update your own C# code afterwards, for example moved namespaces and renamed types.

## Why It Is Safe to Try

- **Read-only until you apply:** The analysis, the plan and every dry run change nothing.
- **A separate branch:** Changes go on a new git branch, `zero-upgrade/<from>-to-<to>`, behind a backup tag named `zero-upgrade-backup-<timestamp>`. One click or one command rolls everything back.
- **Your code stays with you:** To download the clean templates, Power Tools sends aspnetzero.com only your license key and your project's name, UI type and version. Your source code stays on your machine. The one exception is optional and off until you agree to it: an AI assistant of your own can propose the merges (see below).
- **Nothing hidden:** The upgrade writes its reports to a `.zeroupgrade` folder in your project, and never commits it.

## Before You Start

- The **.NET 10 SDK** is installed. Power Tools needs it. The upgrade also checks the tools the new release needs, such as the .NET 11 SDK for v16.0.
- **git** is installed, and your project is a **git repository**.
- Your **working tree is clean**. Commit or stash everything first: Apply does not run on top of uncommitted work.
- You have your **ASP.NET Zero license key**: the NuGet API key of your aspnetzero.com account. It is also the part of your `NuGet.Config` feed URL that reads `nuget.aspnetzero.com/<key>/v3/index.json`.
- Your project **builds** on this machine.

Then install Power Tools, or update it if you already have it. Run the command in the folder that holds your project's `NuGet.Config`, so that the ASP.NET Zero feed is used:

```bash
dotnet tool install -g AspNetZero.PowerTools
# or, if Power Tools is already installed
dotnet tool update -g AspNetZero.PowerTools
```

The upgrade is part of the global tool only, not the Visual Studio extension.

## Upgrading in the Power Tools UI

The screenshots come from a real run on **Acme.Helpdesk**, a customized Angular project upgraded from v15.4 to v15.5. The flow is the same for every release, including v16.0.

Open a terminal in your project folder and run:

```bash
aspnetzero-powertools upgrade
```

Power Tools opens in your browser on the **Upgrade** page. If Power Tools is already open, click **Upgrade** in the sidebar. When your license covers a newer release than your project's, the header shows a badge such as **v15.5.1 available**.

![Power Tools with the release badge in its header](/Images/Blog/power-tools-upgrade-00-power-tools.png)

The page follows the work in five phases: **Prepare**, **Review**, **Apply**, **Finish** and **Verify**. Three things help you find your way:

- **The phase bar** at the top shows where each phase stands.
- **The next step bar** at the bottom always has **one** button for the next thing to do, so you can go through the whole upgrade by clicking it.
- **The ⓘ icons** hold the details. The pages keep their text short; hover over an ⓘ to read more.

### Phase 1: Prepare

Prepare is a short checklist:

- **License:** If your project's `NuGet.Config` holds your key, you are already signed in. Otherwise, paste your license key and click **Sign in**.
- **Clean templates:** Click **Download both templates** in the next step bar. Each version is downloaded once and cached.
- **Tools on this machine:** The .NET SDK, Node.js, the package manager, `dotnet-ef` and git that the **upgraded** project needs. If one is missing, **Install** on its row shows the command first. Node.js is never replaced: a new version goes next to yours.
- **Git working tree:** Tells you right away if anything is uncommitted.
- **Baseline build:** Click **Record baseline**. After the upgrade, Verify compares the build with it and shows what the upgrade added.

![The Prepare checklist with the License row open](/Images/Blog/power-tools-upgrade-01-license.png)

No license key, or do you already have the clean templates? Click **Choose folders myself**, then pick the template your project started from and the target. Power Tools shows the version and UI type it finds in each folder.

![Choosing your own template folders](/Images/Blog/power-tools-upgrade-02-templates.png)

When every row is green, click **Analyze the project**. The analysis only needs the templates, so you can fix the tools and the git tree later, before Apply.

![Prepare with every row ready](/Images/Blog/power-tools-upgrade-03-prerequisites.png)

### Phase 2: Review

Review shows what the upgrade will do, before anything changes. It has four tabs.

**Summary** counts the files that differ, in three cards: **Need you**, **Automatic** and **Yours, kept as they are**. Click a card to see its files. The **readiness score** (0–100) tells you how much manual work to expect; hover over its ⓘ to see what lowered it. **Apply will** lists what Apply is going to do. You can see this screen at the top of this post.

| Score | Meaning |
|---|---|
| 90–100 | Ready to upgrade |
| 75–89 | Low, controlled intervention required |
| 50–74 | Moderate manual work required |
| below 50 | High-risk upgrade |

Under **Advanced: what Apply may settle by itself**, four switches decide what is automatic: merging the files you both changed, replacing generated files, updating package versions and following files ASP.NET Zero moved. Leave them on unless you have a reason, and click **Rebuild the plan** after changing one.

![The plan's switches under Advanced](/Images/Blog/power-tools-upgrade-05-plan.png)

**Rules** lists the migration rules of every release on the way: rules that run during Apply, rules that update your own C# code in Finish, and changes only you can decide. Turn a rule off with its switch, and it stays off.

![The Rules tab](/Images/Blog/power-tools-upgrade-06-rules.png)

**Files** shows what will happen to each file, starting with the ones that **need you**. For each file you can compare **yours with the target**, see **what you changed**, or see **what ASP.NET Zero changed**, with the release notes behind the change on top.

![The Files tab](/Images/Blog/power-tools-upgrade-07-review-files.png)

**Packages** lists every package version the upgrade changes.

The first analysis of a large project takes a few minutes, because it reads three complete source trees. Later runs use a cache and are much faster.

### Phase 3: Apply

Apply checks again that your working tree is clean, the tools are ready and a baseline is recorded. Click **Preview (dry run)** to see every change in the log without writing anything, or go straight to **Apply on a new branch…**:

![The Apply confirmation dialog](/Images/Blog/power-tools-upgrade-09-apply-confirm.png)

When Apply finishes, you are on the new `zero-upgrade/<from>-to-<to>` branch. Template changes and package updates are committed. Files that still hold conflict markers are left out of the commit on purpose, so `git status` shows exactly what is left. The result counts what is waiting for you in Finish.

![The Apply phase after the run](/Images/Blog/power-tools-upgrade-10-apply-done.png)

### Phase 4: Finish

Finish is **one list of everything left for you**: conflicts, files handed back whole, manual steps, the commit, and your own C# code. Pick an item on the left and work on it on the right; finishing one opens the next.

Each conflict shows **your version** and **ASP.NET Zero's version** side by side. Choose **Use yours**, **Use ASP.NET Zero's** or **Keep both**. In the example below, the project added a `tickets` route and ASP.NET Zero added the workflow routes in the same place, so **Keep both** is right. **Save and next file** saves your choices and opens the next file.

![A conflict in the Finish phase](/Images/Blog/power-tools-upgrade-11-resolve.png)

- **Settle the N easy ones** decides, in one click, every block where both sides are the same or only one side changed.
- You can also fix files in your own editor. The list reads your files and git, so it updates either way.
- Files handed back whole and manual steps say what to do. Click **Mark as done** when you have made the change.
- Some manual steps come with a button that does the work: **Create the migration** turns the template's new EF Core migrations into one migration of your own, **Generate a development key** puts the Workflow module's secret key into your user secrets, and **Let the assistant do it** hands code that still uses PrimeNG to your AI assistant.
- **Commit** commits your resolutions on the upgrade branch.
- **Your C# code** checks your own C# against the release's API changes as soon as it opens, and shows only what matched: the files **Update the code** rewrites for you, in its own commit behind its own backup tag, and the places it can only point at. When nothing matches, it is done by itself.

### Let an AI Assistant Propose the Merges (Optional)

Merging a conflict usually means reading both versions and working out how to carry your change into the new code. If you use **Claude Code**, **Codex CLI** or **Cursor CLI** (experimental) on your machine, Power Tools can do that part for you: it asks your assistant to propose the merges for the conflicts and the files handed back whole, and the changes for a manual step you hand to it. The assistant only proposes. Power Tools checks every answer, you can read it as a diff, and nothing is written until you accept it.

1. **Open it:** Click **Resolve with an assistant** at the top of the Finish list. It opens a page of its own, with the files on the left grouped by what is next for each one.
2. **Agree once:** This is the only part of the upgrade that sends code off your machine, so Power Tools asks first, once per project. Each file goes to the assistant you pick, under **your own account** with its vendor, together with the few files that belong with it (for example the rest of an Angular component) so that the answer fits them. Values that look like secrets are masked before sending, and nothing goes to ASP.NET Zero. Click **Allow assistants for this project**.

   ![Agreeing to send files to an assistant](/Images/Blog/power-tools-upgrade-14-assistant-consent.png)

3. **Pick the model:** Power Tools uses the sign-in your assistant already has, for example *Claude Code · Signed in with your plan*, and never asks for an API key. The model and the effort are in the bar at the top of the page. The model list comes from the assistant's own command line, with the version each name stands for, so a new model shows up as soon as you update the assistant. The default is a good start.

   ![Choosing the model, each with the version it stands for](/Images/Blog/power-tools-upgrade-15-assistant-model.png)

4. **Ask:** Click **Ask Claude Code about N files**. The first file is asked alone, then three at a time. The assistant follows one rule: ASP.NET Zero's new release decides the structure, and your change is carried into it. While it works, you see what it is doing for each file, how long each answer took, and, with Claude Code, how much of your plan's limits the run used. An answer that cannot be accepted as it is, for example one that leaves a part undecided, is sent back to the assistant automatically. The answers appear as they arrive, so you can start reviewing at once.

   ![Claude Code answering the files, with each file's progress and the run's tokens](/Images/Blog/power-tools-upgrade-16-assistant-asking.png)

5. **Accept them all at once:** When the answers are in, click **Accept all N**. A single confirmation lists every proposal and names the ones that deserve a second look, such as authorization code. Accept, and every file is written, each with a copy kept so that you can undo it.

   ![Accepting every proposal with one confirmation](/Images/Blog/power-tools-upgrade-17-assistant-accept-all.png)

6. **Or review them one by one:** Click **Review one by one**. Each proposal shows a verdict such as *Ready to accept*, what the assistant did, its choice for each conflict region with the reason, the checks Power Tools ran, and the difference against ASP.NET Zero's new version. A failed check blocks Accept. Click **Accept and next**, **Reject** or **Skip for now**. For sensitive files, such as authorization code, the button is **Accept after review…** and asks you to confirm that you read the whole difference.

   ![Reviewing a proposal](/Images/Blog/power-tools-upgrade-18-assistant-review.png)

7. **Ask again about what is left:** A file the assistant could not settle is listed under **Not settled**, with a one-line reason. Click **Ask again about N files** and the assistant is told what it found the last time; you can also add a note for one file, such as *keep our menu items, use the new layout*. Whatever is still open, you resolve in the conflict editor as usual.

Every accepted file can be undone, one by one or with **Undo all**. The checks catch broken files, not changed behavior, so build and run **Verify** before you commit. Everything this feature stores, including a log of which file went to which assistant, stays in `.zeroupgrade/ai/`, which git ignores.

### Phase 5: Verify

Choose what to run and click **Run validation**. Validation restores and builds the solution, runs the tests, and installs and builds the Angular, React or MVC frontend. It also catches two things upgrades often break: an EF Core model snapshot older than the EF Core packages, and service proxies older than the services they call.

If you recorded a baseline, **Compared with the baseline** shows the warnings, errors and tests before and after, with a **Clean** or **Regressions** verdict. Each check is compared on its own, so the verdict names any check that got worse. When the list in Finish is done, Verify shows **Upgrade complete** with the git commands that merge the upgrade branch into your main branch.

![The Verify phase](/Images/Blog/power-tools-upgrade-12-validate.png)

### Changed Your Mind? Roll Back

Open the **Actions** menu at the top right and click **Roll back to the backup…**. The dialog shows how many upgrade commits will be undone. If you made your own commits after the backup tag, it lists them first, because they would be lost too.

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

`analyze` writes a JSON report, an HTML report you can open in a browser, and a SARIF file for CI tools that annotate pull requests. The UI and the CLI use the same files, so you can, for example, analyze in the terminal and resolve the conflicts in the UI. The AI assistant is available in the UI only.

## Good to Know

- **Upgrades go to the latest release your license covers.** If your license has expired, the upgrade tells you which release it still covers and upgrades to that one.
- **AutoMapper to Mapperly:** ASP.NET Zero replaced AutoMapper with Mapperly in v15.2. If your upgrade crosses that release, your own mappings in `CustomDtoMapper.cs` are converted to Mapperly mappers. To stay on AutoMapper for now, use the `--keep-automapper` option.
- **No license key, or the old version cannot be downloaded?** Point the upgrade at the two clean templates yourself, with **Choose folders myself** in the UI or the `-b` and `-t` options in the CLI.
- **Need help?** Run `aspnetzero-powertools upgrade diagnostics` and attach the JSON file it writes to your support request. It contains the shape of the upgrade, such as versions, counts and the plan, but never your code, your license key, or your user and machine names.

## Learn More

- [Upgrading Your Project with Power Tools Document](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Upgrade)
- [Power Tools Overview](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Overview)
- [Introducing ASP.NET Zero v16.0](https://aspnetzero.com/blog/introducing-asp.net-zero-v16.0)

## Conclusion

Keeping a customized project up to date no longer has to be a long, manual job. The upgrade in Power Tools does the repetitive part for you: it applies ASP.NET Zero's changes, merges the files you both changed, updates your packages and your own code, and hands back only the decisions that really need you. If you like, an AI assistant you already use can propose those merges too, and you stay in control of every change. All of this happens on a separate branch, so you can review everything and roll back with a single click.

Update Power Tools, run `aspnetzero-powertools upgrade` in your project folder, and give it a try with ASP.NET Zero v16.0.

For questions, suggestions, or support, feel free to reach us at:
📩 **[info@aspnetzero.com](mailto:info@aspnetzero.com)**
