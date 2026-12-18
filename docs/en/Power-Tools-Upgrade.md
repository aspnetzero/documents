# Upgrading Your Project with Power Tools

This guide shows how to upgrade an ASP.NET Zero project to the latest release with **ASP.NET Zero Power Tools**. The
upgrade has its own page in the Power Tools web UI and its own commands under `aspnetzero-powertools upgrade`. Both do
the same work and write the same files, so you can switch between them at any point.

The screenshots and terminal output come from real runs on **Acme.Helpdesk**, a customized Angular project going from
**15.4.0 to 15.5.0**. The steps are the same for every release.

> **Is your project on ASP.NET MVC 5.x, with AngularJS or jQuery?** It takes one step before this guide and up to two after
> it. Start with [Migrating from ASP.NET MVC 5.x & AngularJS](Migrating-From-AspNet-Mvc-5-And-AngularJS.md).

## Contents

1. [How the upgrade works](#1-how-the-upgrade-works)
2. [Before you start](#2-before-you-start)
3. [Install](#3-install)
4. [UI or CLI?](#4-ui-or-cli)
5. [Upgrading in the UI](#5-upgrading-in-the-ui)
6. [Upgrading with the CLI](#6-upgrading-with-the-cli)
7. [What the upgrade writes](#7-what-the-upgrade-writes)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. How the upgrade works

The upgrade compares three folders:

| | Folder | What it is |
|---|---|---|
| **A** | Base template | The clean ASP.NET Zero download your project started from (for example 15.4.0) |
| **B** | Your project | Your customized project |
| **C** | Target template | The clean download of the release you are moving to (for example 15.5.0) |

Your changes are `B − A`, and ASP.NET Zero's changes are `C − A`. So the upgrade knows what to do with each file:

- **Only ASP.NET Zero changed it:** the file is updated.
- **Only you changed it:** the file is left alone.
- **You both changed it:** the file is merged. Where the two changes overlap, the file is handed back to you with
  conflict markers.

You don't download A and C yourself. With your license, Power Tools downloads both, named after your project.

**It's safe to try:**

- Analysis, planning and every dry run are **read-only**.
- Changes are made only when you **apply**. They go on a new git branch (`zero-upgrade/…`) behind a backup tag
  (`zero-upgrade-backup-…`), so one click undoes them.
- **Your source code stays on your machine.** To download the templates, Power Tools sends aspnetzero.com only your
  license key and your project's name, UI type and version. The one exception is optional and off until you agree to
  it: an [AI assistant](#let-an-ai-assistant-propose-the-resolutions) of your own can propose conflict resolutions.

---

## 2. Before you start

- [ ] The **.NET 10 SDK** is installed. Power Tools needs it.
- [ ] **git** is installed and your project is a **git repository**.
- [ ] Your **working tree is clean**. Apply refuses to run on top of uncommitted work.
- [ ] You have your **ASP.NET Zero license key**: the NuGet API key of your aspnetzero.com account. It is also the
      part of your `NuGet.Config` feed URL that reads `nuget.aspnetzero.com/<key>/v3/index.json`. *No key?* You can
      choose the two clean templates yourself instead.
- [ ] Your project **builds** on this machine.

> **How long does it take?** The first analysis of a large project takes a few minutes, because it reads three full
> source trees. Later runs use a cache and take under a minute.

---

## 3. Install

The upgrade comes with the Power Tools global tool. Install it from the folder that holds your project's
`NuGet.Config`, so that the ASP.NET Zero feed is used:

```powershell
cd D:\Projects\Acme.Helpdesk
dotnet tool install -g AspNetZero.PowerTools
```

Already have Power Tools? Run `dotnet tool update -g AspNetZero.PowerTools` instead. Then check it:

```powershell
aspnetzero-powertools --version
aspnetzero-powertools upgrade --help
```

The upgrade is not part of the Visual Studio extension.

> **Tip:** Run every command from **inside your project folder**. Then `--project` is never needed.

---

## 4. UI or CLI?

| Use the **UI** when… | Use the **CLI** when… |
|---|---|
| it is your first upgrade | you want to script the upgrade or run it in CI |
| you want to read side-by-side diffs | you prefer working in a terminal |
| you want to settle conflicts with a click, or with an AI assistant | you already know which options you need |

Both read and write the same `.zeroupgrade/` folder, so you can, for example, analyze in the terminal and resolve the
conflicts in the UI.

**The work at a glance** (in the CLI column, `upgrade` stands for `aspnetzero-powertools upgrade`):

| Phase | What happens | In the UI | In the CLI |
|---|---|---|---|
| 1 | Sign in with your license | **Prepare** → License | `upgrade login` |
| 1 | Get the clean templates | **Prepare** → Clean templates | `-b` / `-t`, or nothing (auto-download) |
| 1 | Check the machine's tools | **Prepare** → Tools on this machine | `upgrade prereqs` |
| 1 | Record a baseline build | **Prepare** → Baseline build | `upgrade validate --save-baseline` |
| 2 | Compare the three folders and build the plan | **Analyze the project** | `upgrade analyze` |
| 2 | Read what will happen | **Review** → Summary, Files, Rules, Packages | the HTML report |
| 3 | Apply the changes | **Apply** | `upgrade apply --execute` |
| 4 | Settle conflicts and manual steps | **Finish** | your editor, then `git commit` |
| 4 | Let an AI assistant propose the merges (optional) | **Finish** → Resolve with an assistant | — |
| 4 | Update your own C# code | **Finish** → Your C# code | `upgrade migrate --execute` |
| 5 | Build, test, compare | **Verify** | `upgrade validate --tests` |
| ↩ | Undo | **Actions** → *Roll back to the backup…* | `upgrade rollback --yes` |

---

## 5. Upgrading in the UI

### Open the upgrade page

Open a terminal in your project folder and run:

```powershell
cd D:\Projects\Acme.Helpdesk
aspnetzero-powertools upgrade
```

```
Project found at: D:\Projects\Acme.Helpdesk
ASP.NET Zero Power Tools is running at http://127.0.0.1:5678/upgrade?t=53bd07c2b9a880b5dc4a3e48cf2d2dfe03ca22992601d966
```

Your browser opens Power Tools on its **Upgrade** page. If Power Tools is already open, click **Upgrade** in the
sidebar. Keep the terminal open while you work, and press **Ctrl+C** in it when you are done.

- Power Tools runs **on your machine only**. The `?t=…` part of the address is a token for this run.
- Already have the clean templates? Run `aspnetzero-powertools upgrade -b <base folder> -t <target folder>`.
- `--port` picks the port, and `--no-launch` stops the browser from opening.

![Power Tools with the release badge in its header](images/power-tools-upgrade-00-power-tools.png)

When your license covers a newer release than your project's, the header shows a badge such as **v15.5.1
available**, and **Upgrade** in the sidebar shows the version. While an upgrade is in progress, a band under the header
offers **Continue**.

### Finding your way around

The upgrade runs in five phases: **Prepare → Review → Apply → Finish → Verify**. The page opens on the phase where
the next piece of work is.

- **Header:** the project, the versions (`15.4.0 → 15.5.0`) and, once applied, the upgrade branch. **Actions** holds
  *Analyze again*, *Change template folders…*, the HTML report and *Roll back to the backup…*.
- **Phases:** each phase says where it stands in a few words. A green tick means done, an amber mark means it needs
  you, and a padlock means it opens later.
- **Next step bar:** at the bottom. It always has **one** button for the next thing to do, so you can go through the
  whole upgrade by clicking it.
- **Activity bar:** the very bottom line. It shows what is running and the last line of its log; click it for the
  whole log.
- **ⓘ icons:** the pages keep their text short. Hover over an ⓘ for the details.

Only one operation runs at a time. If you close the tab, the job keeps running and the page reconnects to it.

### Phase 1: Prepare

Prepare is one checklist:

| Row | Needed | What it is |
|---|---|---|
| **License** | Optional | Signs you in, so both clean templates can be downloaded |
| **Clean templates** | Required | The template your project started from, and the target |
| **Tools on this machine** | Before Apply | The .NET SDK, Node.js, the package manager, `dotnet-ef` and git |
| **Git working tree** | Before Apply | Apply needs nothing uncommitted |
| **Baseline build** | Recommended | A build before the upgrade, so Verify can show what is new |

![The Prepare checklist with the License row open](images/power-tools-upgrade-01-license.png)

1. **License.** If your project's `NuGet.Config` holds your key, you are signed in already. Otherwise paste your
   license key and click **Sign in**.
2. **Clean templates.** Click **Download both templates** in the next step bar. They are cached, so each version is
   downloaded once. No license key? Click **Choose folders myself** (or **Use my own folders instead…**) and pick the
   two folders. Power Tools shows the version it finds in each.

   ![Choosing your own template folders](images/power-tools-upgrade-02-templates.png)

3. **Tools on this machine** are checked when the page opens. If one is missing, **Install** on its row shows the
   command first. Node.js is never replaced: a new version goes next to yours.
4. **Git working tree.** Commit or stash what it lists. Files under `AspNetZeroRadTool/` are templates Power Tools
   refreshed when it opened the project; commit them too.
5. **Baseline build.** Click **Record baseline**. Tick *Run the tests too* to compare tests as well.

![Prepare with every row ready](images/power-tools-upgrade-03-prerequisites.png)

Then click **Analyze the project**. The analysis is read-only. It only needs the templates, so you can fix the tools
and the git tree later, before Apply.

### Phase 2: Review

Review shows what the upgrade will do, before anything changes. It has four tabs.

**Summary** counts the files that differ, in three cards: **Need you**, **Automatic** and **Yours, kept as they
are**. Click a card to see its files. The **readiness score** (0–100) says how much manual work to expect; hover over
its ⓘ to see what lowered it. **Apply will** lists what Apply is going to do.

| Score | Meaning |
|---|---|
| 90–100 | Ready to upgrade |
| 75–89 | Low, controlled intervention required |
| 50–74 | Moderate manual work required |
| below 50 | High-risk upgrade |

![The Summary tab of Review](images/power-tools-upgrade-04-analyze.png)

**Advanced: what Apply may settle by itself** holds four switches. Leave them on unless you have a reason, and click
**Rebuild the plan** after changing one:

| Switch | When on |
|---|---|
| Merge files you both changed | Edits on different lines are combined; markers are left where they overlap |
| Replace generated files | Power Tools output is taken from the target, since you can generate it again |
| Update package versions | Versions are raised where you still have the base template's version |
| Follow files ASP.NET Zero moved | Your copy moves with the template's |

![The plan's switches under Advanced](images/power-tools-upgrade-05-plan.png)

**Files** lists every file with what will happen to it. **Needs you** is shown first. For the selected file you can
compare **Yours vs target**, **What you changed** or **What ASP.NET Zero changed**, and read **Why ASP.NET Zero
changed this file**. Press `/` to search and `↑` / `↓` to move.

![The Files tab of Review](images/power-tools-upgrade-07-review-files.png)

**Rules** lists the migration rules of every release on the way: rules that **run during Apply**, rules that update
**your C# code** in Finish, and changes **for you to decide**. Turn a rule off with its switch; it stays off.

![The Rules tab of Review](images/power-tools-upgrade-06-rules.png)

**Packages** lists every package version the upgrade changes.

Changed something in your project since? **Actions → Analyze again.**

### Phase 3: Apply

Apply shows what it will do and checks what it needs: nothing uncommitted, the tools, and (recommended) a baseline.
Each has a **Fix in Prepare** link if it is missing.

1. Click **Preview (dry run)** to see every change in the log without writing anything (optional).
2. Click **Apply on a new branch…** and confirm:

   ![The Apply confirmation dialog](images/power-tools-upgrade-09-apply-confirm.png)

When Apply finishes:

- You are on the new `zero-upgrade/15.4.0-to-15.5.0` branch, and the backup tag marks where you started.
- Template changes and package updates are **committed**. Files that still hold conflict markers are left out of the
  commit, so `git status` shows exactly what is left.
- The **Applied** card counts what is left for you, and the next step bar takes you to **Finish**.

![The Apply phase after the run](images/power-tools-upgrade-10-apply-done.png)

Some files are never merged automatically: EF Core migrations, `DbContext` classes, authentication and authorization
code, and module wiring. They are **handed back whole** for you to merge, even when a merge would have worked.

### Phase 4: Finish

Finish is **one list of everything left for you**. Pick an item on the left and work on it on the right; finishing one
opens the next.

| Section | What it holds | Done when |
|---|---|---|
| **Conflicts** | Files with `<<<<<<<` markers | No markers are left |
| **Handed back whole** | Files the upgrade would not merge | You carry the change over and click **Mark as done** |
| **Files to check** | Generated files you edited, moves to confirm | You click **Mark as done** |
| **Manual steps** | What the release asks you to do by hand | The tool does it when you ask, or you click **Mark as done** |
| **Commit** | What you resolved, still uncommitted | You click **Commit** |
| **Your C# code** | What the release's API changes touch in your own C# | You click **Update the code**, or nothing matched |
| **Good to know** | What the release changed that asks nothing of this project | Nothing to do; not counted |

The list reads your files and git, so a file you fix in your own editor counts too.

**Conflicts.** Each conflict block shows **Yours** and **ASP.NET Zero's** side by side. Choose **Use yours** (`1`),
**Use ASP.NET Zero's** (`2`) or **Keep both** (`3`). In the example, the project added a `tickets` route and
ASP.NET Zero added the workflow routes in the same place, so **Keep both** is right.

![A conflict block in Finish](images/power-tools-upgrade-11-resolve.png)

- **Settle the N easy ones** decides every block where both sides are the same, or only one side changed.
- **Save and next file** writes your choices and opens the next file. Blocks you did not decide keep their markers.

**Handed back whole, files to check, manual steps.** Each item says what to do (**Do:**), and a file item shows its
diff against the target. Click **Mark as done** when you are finished.

Some manual steps need a decision or a tool run the upgrade does not make on its own, so they wait for you, with a
button that does the work:

| Step | Button | What it does |
|---|---|---|
| New EF Core migrations, and a model snapshot to reconcile | **Create the migration** | Keeps your model snapshot (as it was before the upgrade), takes the template's new migrations out again and runs `dotnet ef migrations add Upgraded_To_AspNetZero_<version>`, so one migration of your own holds the same changes. Nothing is committed; **Undo** puts everything back. Settle your DbContext first: the migration is made from the model your code defines. |
| A secret key the release needs, such as the Workflow module's | **Generate a development key** | Puts one new 32-byte key into the user secrets of every host (Web.Host, Web.Mvc), as `dotnet user-secrets set` would. A key already there is never replaced, and the key never goes into a file of the project. On a server, set the environment variable it names instead. |
| Code of your own that still uses what the release replaced, such as PrimeNG | **Let the assistant do it** | Searches your code for the step again and puts each file it finds on the assistant's list (see below). The step is marked done once every file's proposal is accepted. |

The step is marked done when the work succeeds.

**A file ASP.NET Zero moved.** When a release moves a file you had changed, such as `AppPermissions.cs` from
`*.Core` to `*.Core.Shared` in 15.5, the upgrade keeps your copy at the old place rather than lose your change. Kept,
it declares the same type as the new file and hides it from its own project, so the build fails on everything only
the new one has. The item says where the file went, lists what you changed in it, and offers
**Carry my changes over**: your changes, compared with the template your project came from, go into the file at its
new place, and the old file is deleted. Lines you only added are put after the same line in the new file, at its
indent, even when the release reshaped the file. A change the tool cannot place is not guessed at: it says so, and
**Merge with conflict markers** writes it as a conflict to resolve like any other. **Undo** puts both files back as
they were.

**Commit.** Commits what you resolved, with the message you give. It waits until no file holds conflict markers.

**Your C# code.** The release's API changes (moved namespaces, renamed types, removed members) are checked against
your own C# as soon as the item opens and no file holds conflict markers. The check changes nothing, and only what
matched is shown: the files **Update the code** can rewrite for you, and, under **To look at**, the places it can only
point at, such as a changed method signature, each with what changed and the file and line. **Update the code**
makes its own commit, behind its own backup tag, so it can be rolled back by itself; commit what you resolved first.
When nothing in your code matches, the item is done by itself. **Check again** reads the code again after you change
it.

#### Let an AI assistant propose the resolutions

If you use **Claude Code**, **Codex CLI** or **Cursor CLI** (experimental) on this machine, Power Tools can ask it to
propose the merges for the files under **Conflicts** and **Handed back whole**, and the changes for a manual step you
hand to it with **Let the assistant do it**. It is optional: you can ignore it and resolve everything yourself.

The assistant only proposes. Power Tools checks every answer, you read it as a diff, and nothing is written until you
accept it.

1. **Open it.** Click **Resolve with an assistant** at the top of the Finish list. It opens a page of its own: the
   files on the left, grouped by what is next for each, and on the right either the **Overview** or the file you
   picked. **Finish list** at the top takes you back.
2. **Agree once.** This is the one part of the upgrade that sends code off your machine, so Power Tools asks first,
   once per project. The files go to the assistant you pick, under **your own account** with its vendor, together
   with the few files that go with each one (the rest of an Angular or React component, or an interface and its
   class) so that its answer agrees with them. Values that look like secrets are masked before sending, and nothing
   goes to ASP.NET Zero. Click **Allow assistants for this project**.

   ![Agreeing to send files to an assistant](images/power-tools-upgrade-14-assistant-consent.png)

3. **Check the assistant.** A card on the Overview shows the assistant Power Tools found and how it is signed in, for
   example *Claude Code · Signed in with your plan*. Click **Change** to pick another one, choose how many files are
   asked **At a time**, or **Test the connection** (a short request that carries none of your code). Power Tools uses
   the sign-in the command line already has and never asks for an API key.
4. **Choose the model and the effort.** Both are in the bar at the top of the page:
   - **Model**: the assistant's default, one of the models its command line offers, or **Another model…** to type
     any name it accepts. The list comes from the command line itself, so a new model shows up when you update it.
     Each name shows the version it stands for, such as *Opus 5.5*, and so does the default
     (*Default model · Opus 5.5*). **Look up the model versions** (in the assistant card) learns them with one short
     request per name that carries none of your code.
   - **Effort** (Claude Code and Codex CLI): how long it may think. A lower effort answers sooner and uses less of
     your plan; a higher one helps with a file it could not settle. Most conflicts do not need more than the default.

   ![Choosing the model, each with the version it stands for](images/power-tools-upgrade-15-assistant-model.png)

5. **Ask.** Click **Ask Claude Code about N files**. Each file is one request, usually a minute or two. The first file
   is asked alone; once its answer is in, three are asked at a time. The answers appear as they arrive, so you can
   start reviewing at once. **Stop** cancels the requests in flight and keeps the answers already in.

   The assistant is told to decide every region by one rule: ASP.NET Zero's new release decides the structure, and
   your change is carried into it, or kept working beside it when the new structure has no place for it. An answer
   that cannot be accepted as it is (edits that do not match the file, a failed check, or a part left undecided) is
   sent back automatically, at most three requests per file, and the best answer is kept.

   While it runs, the Overview lists every file of the run: the ones being asked, with the last line of what the
   assistant is thinking, and the ones answered, with how long each took and how many tokens it read and wrote. For
   Claude Code, it also shows how much of your plan's 5-hour and weekly limits is used. A file's **Assistant output**
   tab shows the assistant's reasoning as it streams in, and keeps the whole answer afterwards.

   ![Claude Code answering the files, with each file's progress and the run's tokens](images/power-tools-upgrade-16-assistant-asking.png)

6. **Accept them all, or review them one by one.** Once answers are in, the Overview offers **Accept all N**: one
   confirmation lists every proposal ready to review and names what deserves a second look (a file in a sensitive
   area, a file settled only in part, a change outside the conflicts). Each file is written as accepting it alone
   would write it, with its own copy kept, so you can still undo any of them.

   ![Accepting every proposal with one confirmation](images/power-tools-upgrade-17-assistant-accept-all.png)

   To read them first, click **Review one by one**. The **Proposal** tab shows:
   - a verdict at the top, such as *Ready to accept* or *Claude Code could not settle this file*,
   - what the assistant did, its notes for you, and the model, effort, time and tokens of the request,
   - **Region by region**: its choice for each conflict block, with the reason,
   - the checks Power Tools ran (no marker left, every masked value put back, the file still parses). **A failed
     check blocks Accept**,
   - the difference against ASP.NET Zero's new version: green is what it keeps of yours, red is what it leaves out.

   Then click **Accept and next**, **Reject**, or **Skip for now**. A file in a sensitive area, such as authorization
   code, has **Accept after review…** instead, and asks you to confirm that you read the whole difference.

   ![Reviewing a proposal](images/power-tools-upgrade-18-assistant-review.png)

7. **Ask again about what is not settled.** Files the assistant could not settle are under **Not settled**, each
   with a one-line reason. Click **Ask again about N files**: the assistant is told what it found the last time, and
   a higher effort often settles the rest. To tell it what you want for one file, open it and write a note in the box
   next to **Ask … again**, for example *keep our menu items, use the new layout*. Whatever is still open after that,
   resolve in the conflict editor.

When a proposal is waiting for a file, the file's own page in Finish says so and offers **Review the proposal**, so
you can switch between resolving by hand and reviewing at any time.

The files are grouped by what you need to do:

| Group | Meaning |
|---|---|
| **Asking now** | The assistant is working on it; its **Assistant output** tab shows what it is doing |
| **Ready to review** | A proposal is waiting for you |
| **Not settled** | The assistant could not settle the file, the request failed, or a check failed |
| **Not asked yet** | No proposal yet. Open the file to ask about it alone. During a run, the files waiting their turn are **Queued**. A file a manual step was handed over for carries a **Manual step** badge and the lines the step found |
| **Accepted** | Written to your project. **Undo** puts the file back as it was; **Undo all** at the top of the group does it for every file, except one edited since |
| **Resolve by hand** | Not offered to an assistant: not UTF-8, deleted on one side, or over 300,000 characters |

> A proposal that passes every check can still be wrong: the checks catch broken files, not changed behavior. Build
> and run **Verify** before you commit.

Good to know:

- **Use an assistant I already have open instead** (under **Change**) writes the task into `.zeroupgrade/ai/handoff/`
  and gives you one line to paste into any assistant that can read files. **Import proposals** brings its answers in
  for the same checks and review.
- If an API key such as `ANTHROPIC_API_KEY` is set in your environment, the assistant would bill per use instead of
  your plan. Power Tools tells you and offers to leave it out.
- Everything this feature stores is in `.zeroupgrade/ai/`, which git ignores, including `audit.jsonl`, a log of which
  file went to which assistant, and `transcripts/`, what the assistant showed for each file. **Withdraw consent**
  (under **Change**) turns the feature off again.
- The token counts and the API price are what the assistant's command line reports. Signed in with a plan, you are
  not billed that price; the requests count against the plan's limits instead.
- To add another assistant, or follow a renamed flag, describe it in `~/.zeroupgrade/ai-agents.json`.

### Phase 5: Verify

Tick what to run, then click **Run validation**:

| Option | What it does |
|---|---|
| Restore and build | A full rebuild. Also checks the EF Core model snapshot and the service proxies |
| Run the tests | `dotnet test` across the solution |
| Start the application | Starts the host (`*.Web.Host`, or `*.Web.Mvc`) in the background and waits until it answers, so a startup error shows here instead of on your first run. It runs against a database name that does not exist (yours with `_UpgradeCheck` added), so your own database is never opened, and it is stopped afterwards |
| Frontend | Installs the Angular, React or MVC packages, then runs their build and lint scripts |

**What to fix.** When the build or the frontend build fails, Verify reads the errors and groups them by cause, with
the fix next to each:

| Cause | Fix |
|---|---|
| A file ASP.NET Zero moved, kept at the old place, hides the new one (for example, `'AppPermissions' does not contain a definition for …`) | **Carry my changes over**, as in Finish |
| A file still uses AutoMapper, which the release replaced | **Convert AutoMapper again**. Registrations ASP.NET Zero itself dropped no longer hold the file back |
| The frontend uses a service or DTO that `service-proxies.ts` does not have yet (for example, `Property 'getProductStockSummary' does not exist on type 'DashboardServiceProxy'`) | **Regenerate the service proxies** |
| A Finish item that does not compile | **Open in Finish**, or **Open it again in Finish** if it was marked done. If you resolved its conflict and the merged result does not compile, **Let the assistant fix these** |
| Anything else, grouped by what the compiler says | **Let the assistant fix these**: each file goes on the assistant's list with its errors |

Most frontend warnings are left out. One is not: Angular's `NG8103` says a template uses `*ngIf` or `*ngFor` without
importing it. The build passes, but that part of the page does not render. ASP.NET Zero's Angular components are
standalone since 15.x, so a page you added before needs its own `imports`.

**Show where** lists the file and line of each error. A hundred errors often come down to one cause, so start at the
top and run validation again after each fix. Errors that the last run found in a file you have since carried over or
removed show at the bottom as **fixed**, until the next run confirms it.

**Service proxies and database.** What you would otherwise run by hand after an upgrade:

- **Regenerate the service proxies** does what `refresh.bat` does, without starting the host yourself: the tool
  starts it in the background (again against a database name that does not exist), runs NSwag with your
  `service.config.nswag` against it, and stops it. It needs the frontend packages installed: run validation with
  **Frontend** once, or `npm install` in the frontend folder.
- **Update the development database** runs your `*.Migrator` project, which applies the migrations to the database
  its `appsettings.json` names, and to each tenant database. It changes your database, so it asks first and names the
  server and database. Connection strings never reach the log.

If you recorded a baseline, **Compared with the baseline** shows the warnings, errors and tests before and after,
with a **Clean** or **Regressions** verdict. Each check is compared with its own baseline, so a fix in one check
cannot hide a new problem in another: the verdict names the check that got worse, even when the totals went down.

![The validation result compared with the baseline](images/power-tools-upgrade-12-validate.png)

When Finish is done and the validation is up to date, **Upgrade complete** shows the git commands that merge the
upgrade branch into your main branch. Keep the backup tag until the upgraded project is released.

### Undo

**Actions → Roll back to the backup…** resets the project to the last backup tag:

![The rollback confirmation dialog](images/power-tools-upgrade-13-rollback.png)

The dialog shows how many upgrade commits will be undone. If you made **your own commits** after the backup tag, it
lists them first, because they would be lost too. Uncommitted changes are always discarded.

The C# update has its own backup tag, so the first rollback after it undoes only the C# update. Roll back again to
undo the whole run.

---

## 6. Upgrading with the CLI

Here is the whole upgrade in commands. Each step is explained below.

```powershell
cd D:\Projects\Acme.Helpdesk

aspnetzero-powertools upgrade inspect                      # 1. what does the upgrade see?
aspnetzero-powertools upgrade login --api-key <key>        # 2. once per machine
aspnetzero-powertools upgrade validate --save-baseline     # 3. record the build before upgrading
aspnetzero-powertools upgrade analyze                      # 4. download templates + compare (read-only)
aspnetzero-powertools upgrade apply                        # 5. dry run
aspnetzero-powertools upgrade apply --execute              #    apply on a new branch
#                                                            6. resolve conflicts, commit
aspnetzero-powertools upgrade migrate                      # 7. dry run of the semantic rules
aspnetzero-powertools upgrade migrate --execute            #    apply them
aspnetzero-powertools upgrade validate --tests             # 8. build + test, compare with the baseline

aspnetzero-powertools upgrade rollback --yes               # undo, if anything looks wrong
```

Every command has `--help`. Commands that change files do nothing without `--execute` (or `--yes` for `rollback`).
Without it, they only show what would happen. Without a command, `aspnetzero-powertools upgrade` opens the upgrade
page of the UI.

### 1. Inspect your project

```powershell
aspnetzero-powertools upgrade inspect
```

```
Project root:      D:\Projects\Acme.Helpdesk
Project type:      ASP.NET Zero Angular
Detected version:  15.4.0  (confidence 99 %)
Database provider: EntityFrameworkCore
Package manager:   Pnpm
Target frameworks: net10.0, net10.0-android, net10.0-ios
Runtime:           .NET (Core)
Multi-tenancy:     Enabled
Root namespace:    Acme.Helpdesk
Application area:  App
Solution:          Acme.Helpdesk.Web.sln
Git repository:    Detected
Working tree:      Clean
...
```

Check the **detected version**: the base template is downloaded for that version. If it's wrong, give the right one
to `analyze` with `--from 15.4.0`.

### 2. Sign in

```powershell
aspnetzero-powertools upgrade login --api-key <your-key>
aspnetzero-powertools upgrade whoami
```

The key is saved in `~/.zeroupgrade/credentials.json`, and the UI uses it too. If you run `login` without
`--api-key` inside a project, the key is read from the project's `NuGet.Config`. `whoami` shows the license and
where the key came from.

### 3. Record a baseline

```powershell
aspnetzero-powertools upgrade validate --save-baseline            # build
aspnetzero-powertools upgrade validate --tests --save-baseline    # build + tests
```

Run this **before** upgrading, on your current branch. Afterwards, `validate` reports only what the upgrade added.

### 4. Check the prerequisites (optional)

```powershell
aspnetzero-powertools upgrade prereqs --target D:\Projects\Templates\v15.5.0
```

```
  + .NET SDK         10.0.100         needs 10.0+
      target frameworks in the target template
      Satisfies the 10.0.100 pin in the target template's global.json (...\v15.5.0\global.json).

  + Node.js          24.17.0          needs 22.22.3+
      inferred from Angular ^22.2.3 in src/Acme.Helpdesk.Web.Host/package.json

  + pnpm             11.15.1          needs 11.15.1+
      packageManager "pnpm@11.15.1"

  + dotnet-ef        10.0.0           needs 10.0+
      Microsoft.EntityFrameworkCore packages in the target template

Everything this upgrade needs is installed.
```

To install what is missing:

```powershell
aspnetzero-powertools upgrade prereqs install            # show what would be installed; change nothing
aspnetzero-powertools upgrade prereqs install --execute  # install, asking before each tool
```

You can skip this step: `apply --execute` and `migrate --execute` run the same check before they change anything.

### 5. Analyze

With a license, the upgrade downloads both clean templates:

```powershell
aspnetzero-powertools upgrade analyze
```

Or point at templates you already have:

```powershell
aspnetzero-powertools upgrade analyze -b D:\Projects\Templates\v15.4.0 -t D:\Projects\Templates\v15.5.0
```

```
Analyzing (three-way comparison)...
  Reading your project...
  Reading the base template (15.4.0)...
  Reading the target template (15.5.0)...
  Comparing 10,309 files against both templates...

Source version:  15.4.0 (99 % confidence)
Target version:  15.5.0 (99 % confidence)
Template type:   Angular

Readiness score: 50/100  (Moderate manual work required)
     -40  High-risk conflict (x8)
     -10  File of your own code to change before it builds (x2)

  Files analyzed                11,890
  Customer-modified files           14
  Automatically mergeable        3,672
  Three-way merges                   5
  Manual review required             3
  High-risk conflicts                8
  ...

High-risk files (8):
  ! src/Acme.Helpdesk.Core.Shared/Authorization/AppPermissions.cs
      Both sides changed authentication/authorization code; review carefully before merging.
  ! src/Acme.Helpdesk.Web.Host/src/app/app.routes.ts
      Both you and ASP.NET Zero changed this file; a manual merge is required.
  ...

JSON report:  D:\Projects\Acme.Helpdesk\.zeroupgrade\upgrade-analysis.json
HTML report:  D:\Projects\Acme.Helpdesk\.zeroupgrade\upgrade-report.html
SARIF:        D:\Projects\Acme.Helpdesk\.zeroupgrade\upgrade-analysis.sarif
```

Open **`upgrade-report.html`** in a browser to read the summary, the file lists and the diffs.

When the upgrade downloads the templates, the target is always the **latest release your license covers**. There is
no option to stop at an older release.

### 6. Apply

Start with a dry run. It changes nothing:

```powershell
aspnetzero-powertools upgrade apply
```

```
Dry-run — no changes will be made.

[dry-run] 3667 file operations would be applied.
[dry-run] Three-way merge: 4 of 5 both-sides-changed files combined cleanly, 1 left with conflict markers.
[dry-run] Package versions (102): 102 updated.
[dry-run] 32 semantic rule(s) still to run — they need the new packages restored first.
[dry-run] 18 items still need manual work:
        4  Conflicts to merge
       13  Migration steps to do by hand
        1  Package version changes
...
Re-run with --execute to apply changes on a dedicated branch.
```

Then apply for real:

```powershell
aspnetzero-powertools upgrade apply --execute
```

```
Applying upgrade plan (branch + backup tag + template changes + merges + packages)...

Applied 3667 file operations on branch 'zero-upgrade/15.4.0-to-15.5.0' (backup tag 'zero-upgrade-backup-20261126-065907').
Three-way merge: 4 of 5 both-sides-changed files combined cleanly, 1 left with conflict markers.
...
18 items still need manual work:
        4  Conflicts to merge
       13  Migration steps to do by hand
        1  Package version changes
      - src/Acme.Helpdesk.Core.Shared/Authorization/AppPermissions.cs
      - src/Acme.Helpdesk.Core/Authorization/AppAuthorizationProvider.cs
      - src/Acme.Helpdesk.Web.Host/.npmrc
      - src/Acme.Helpdesk.Web.Host/src/app/app.routes.ts
Not run until the above is resolved: build, final-report, test.
Checklist: D:\Projects\Acme.Helpdesk\.zeroupgrade\manual-actions.md
Skipping the build: 1 file(s) still hold unresolved changes.
    Blocked until they are resolved: build, final-report, test.
    Resolve them, then run 'aspnetzero-powertools upgrade validate --tests'.
To undo everything: aspnetzero-powertools upgrade rollback --tag zero-upgrade-backup-20261126-065907
```

You don't need to run `plan` first, because `apply` builds the plan itself. Run `plan` only if you want to read or
change `upgrade-plan.json` before applying.

### 7. Resolve what is left

Your to-do list lives in two places.

**`git status`** shows the files that still contain conflict markers:

```
$ git status --short
 M src/Acme.Helpdesk.Web.Host/src/app/app.routes.ts
```

**`.zeroupgrade/manual-actions.md`** is the full checklist, with what to do for each item:

```markdown
## Conflicts to merge (4)

- [ ] `src/Acme.Helpdesk.Web.Host/src/app/app.routes.ts` — You and ASP.NET Zero changed the same lines —
      1 overlapping change(s) the merge could not decide.
      Open the file and resolve the '<<<<<<<' markers, keeping your logic and the template's new behaviour.

## Migration steps to do by hand (13)

- [ ] `**/src/*.Web.{Host,Mvc}/appsettings.json` — Give the Workflow module its secret encryption key — …
```

Resolve the markers in your editor, or run `aspnetzero-powertools upgrade` and work through **Finish**, which can also
add the EF Core migration, write the development key and hand code steps such as PrimeNG to an assistant. Then
commit:

```powershell
git add -A
git commit -m "Resolve upgrade conflicts"
```

### 8. Update your own C# code

Once the solution builds again, run the semantic rules:

```powershell
aspnetzero-powertools upgrade migrate              # dry run: report only
aspnetzero-powertools upgrade migrate --execute    # apply the automatic fixes
```

```
Loading solution: D:\Projects\Acme.Helpdesk\Acme.Helpdesk.All.sln ...
Loaded 19 projects (3 workspace warnings; some projects may not have loaded).

Diagnostics (2):
  15.4-to-15.5/api-constructor-changed-…-chatcontrollerbase (1x) — ChatControllerBase's constructor changed
      D:\Projects\Acme.Helpdesk\src\Acme.Helpdesk.Web.Host\Controllers\ChatController.cs:15
  15.4-to-15.5/api-signature-changed-…-generatesessionid (1x) — IQrLoginManager.GenerateSessionId changed
      D:\Projects\Acme.Helpdesk\src\Acme.Helpdesk.Core\Authorization\QrLogin\QrLoginHub.cs:27

[dry-run] 0 of 2 diagnostics are auto-fixable. Re-run with --execute to apply.
```

Each diagnostic points to a file and line in **your** code that no longer fits the new release. Fixes that can be
made safely, such as moved namespaces and renamed types, are applied with `--execute`. The rest are yours to fix.

### 9. Validate

```powershell
aspnetzero-powertools upgrade validate --tests
```

With a baseline saved, the run ends with a comparison like this:

```
                    before     after    change
  warnings               4         7        +3
  errors                 0         0         -
  tests passed         326       326         -

  New warnings introduced:     3
```

Add `--frontend` to also install and build the Angular, React or MVC front end, or `--all` for both. Add `--host` to
also start the application in the background and check that it answers; it runs against a database name that does
not exist, so your own database is never opened.

### 10. Undo

```powershell
aspnetzero-powertools upgrade rollback          # shows what would happen
aspnetzero-powertools upgrade rollback --yes    # does it
```

```
This will run 'git reset --hard' on: D:\Projects\Acme.Helpdesk
Target tag: zero-upgrade-backup-20261126-065907
Uncommitted changes will be discarded.
Undoes 2 commit(s) made by the upgrade.
Re-run with --yes to proceed.
```

- `rollback` goes back to the **latest** backup tag. To go back further, use `--tag <tag>`. Every `apply --execute`
  and `migrate --execute` creates its own tag.
- If you committed something yourself after the backup tag, `rollback` lists those commits and stops. Add `--force`
  only if you really want to discard them.

### Options you may need

| Option | Command | Use it when |
|---|---|---|
| `-p <folder>` | all | You are not running from inside the project |
| `-b <folder>` / `-t <folder>` | `analyze`, and `upgrade` itself (the UI) | You have the clean templates as folders |
| `--from <version>` | `analyze`, `migrate` | The detected version is wrong |
| `--skip-rule <id>` | `plan`, `apply` | You want to turn one migration rule off. Use the id exactly as printed, for example `15.4-to-15.5/…` |
| `--keep-automapper` | `plan`, `apply` | You are crossing 15.2 and want to stay on AutoMapper for now |
| `--no-merge` | `plan`, `apply` | You want to merge every both-sides file yourself |
| `--no-build` | `apply` | You want to skip the build after applying |
| `--refresh-templates` | `analyze` | You want the clean templates downloaded again |
| `--no-cache` | `analyze` | You want every file re-read |

`aspnetzero-powertools upgrade --help` lists every command, and `aspnetzero-powertools upgrade <command> --help`
every option of one.

---

## 7. What the upgrade writes

**In your project, under `.zeroupgrade/`.** The upgrade never commits this folder, and doesn't count it as an
uncommitted change.

| File | What it holds |
|---|---|
| `upgrade-analysis.json` | The full analysis, which later commands read |
| `upgrade-report.html` | The analysis as a page to read in a browser |
| `upgrade-analysis.sarif` | The diagnostics, for CI tools that annotate pull requests |
| `upgrade-plan.json` | What `apply` will do, including rules you turned off |
| `manual-actions.md` | The checklist of what is left for you (written by `apply --execute`) |
| `manual-actions.json` | The same list, for the UI's **Finish** phase |
| `remaining-state.json` | Which of those items you marked done in the UI |
| `journal-*.json` | A record of each applied run |
| `baseline.json` / `validation.json` | The saved baseline and the latest validation result, with the build's errors |
| `carried.json`, `carried/` | Moved files whose changes you carried over, and both files as they were, for **Undo** |
| `cache.json` | File hashes that make later analyses fast |
| `ai/` | Only if you use an AI assistant: your consent, its proposals, `audit.jsonl` (which file went to which assistant) and `handoff/` |

**In git:**

| Name | What it is |
|---|---|
| `zero-upgrade/<from>-to-<to>` | The branch the upgrade happens on |
| `zero-upgrade-backup-<timestamp>` | A backup tag before each run. `rollback` resets to it |
| commits ending in `(zero-upgrade)` | The upgrade's own commits, separate from yours |

**On your machine, under `~/.zeroupgrade/`:**

| Folder | What it holds |
|---|---|
| `credentials.json` | Your saved license key |
| `templates/` | Downloaded clean templates. `aspnetzero-powertools upgrade cache clear` removes them |
| `tools/` | Tools that `prereqs install` installed. `aspnetzero-powertools upgrade prereqs clean` removes them |
| `ai-agents.json` | Optional. Another AI assistant, or changed flags for a known one |

The upgrade leaves Power Tools' own files alone: `aspnet-core/AspNetZeroRadTool/` is not compared, except your
`config.json`, your entity `*.json` files and your `*.custom.txt` templates.

---

## 8. Troubleshooting

**"Blocked: git working tree" on Apply, or a preflight error in the CLI.**
Commit or stash your changes. If the uncommitted files are under `aspnet-core/AspNetZeroRadTool/`, Power Tools
refreshed its templates when it opened the project; commit them too. If the project is not a git repository yet,
run: `git init && git add -A && git commit -m "before upgrade"`.

**"This license cannot download your starting template."**
Your license can download the latest release but not the older one your project started from. This usually happens
when the license was bought after the project was created. Get that clean template another way and pass it with
`-b`, or click **Choose template folders…** and pick it.

**"Could not use the key that was found."**
The key in your project's `NuGet.Config`, or the saved one, is not accepted. Sign in with the right key:
`aspnetzero-powertools upgrade login --api-key <key>`. Run `aspnetzero-powertools upgrade whoami` to see which key
is being used.

**The detected version is wrong.**
Give the right one with `--from <version>`. In the UI, choose the clean template of the right version under
**Clean templates → Change…**. The base template must be the release your project was generated from.

**The first analysis is slow.**
That is normal. It reads three full source trees. Later runs use the cache. If you suspect the cache is stale, use
`--no-cache` or `aspnetzero-powertools upgrade cache clear`.

**"Skipping the build" after Apply.**
Files still contain conflict markers, and a build would fail for that reason alone. Resolve them, commit, then run
`aspnetzero-powertools upgrade validate --tests`.

**The build fails with dozens of `'AppPermissions' does not contain a definition for …` errors.**
ASP.NET Zero moved the file, and your changed copy was kept at the old place, where it hides the new one. Verify
names it under **What to fix**; **Carry my changes over** moves your changes into the new file and deletes the old
one. The same goes for any type the release moved to another project.

**Verify says "Regressions" although the totals went down.**
Each check is compared with its own baseline. The verdict names the check that got worse, for example
*Restore NuGet packages (+1 error)*. Open the log from the activity bar to see the new error.

**Rollback stops and lists commits.**
Those are your own commits made after the backup tag. Rolling back would delete them. Keep them, or run
`rollback --yes --force` if you really want them gone.

**"Code generation is running on this project", or "Another operation is still running."**
Power Tools runs one operation on a project at a time. The upgrade step can start once the code generation or the
other upgrade job finishes; the page notices by itself.

**The AI assistant is not found, or not signed in.**
Power Tools looks for `claude` (Claude Code), `codex` (Codex CLI) or `grok` / `cursor-agent` (Cursor CLI) and uses the
sign-in that command already has. Sign in once in a terminal, for example `claude` or `codex login`, then click
**Change → Test the connection**. Installed somewhere else? Describe it in `~/.zeroupgrade/ai-agents.json`.

**A proposal failed a check, or the assistant handed a file back.**
Accept stays blocked for a failed check. Read the assistant's notes, then click **Ask … again**, or resolve the file
yourself in the conflict editor. Every proposal is optional: rejecting one changes nothing in your project.

**You need help from support.**
Run `aspnetzero-powertools upgrade diagnostics` and attach the JSON file it writes. It contains the shape of the
upgrade, such as versions, counts and the plan. It never contains your code, your license key, or your user and
machine names. Read it before you send it.
