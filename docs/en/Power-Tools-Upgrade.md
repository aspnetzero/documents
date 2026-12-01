# Upgrading Your Project with Power Tools

This guide shows how to upgrade an ASP.NET Zero project to the latest release with **ASP.NET Zero Power Tools**,
step by step. The upgrade is part of Power Tools: it has its own page in the Power Tools web UI, and its own
commands under `aspnetzero-powertools upgrade`. The page and the commands do the same work and write the same
files, so you can switch between them at any point.

The screenshots and terminal output come from real runs. The project is **Acme.Helpdesk**, a customized Angular
project going from **15.4.0 to 15.5.0**.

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

Your changes are `B − A`, and ASP.NET Zero's changes are `C − A`. Knowing both, the upgrade can tell three kinds of
file apart:

- **Files only ASP.NET Zero changed** are updated automatically.
- **Files only you changed** are left alone.
- **Files you both changed** are merged. Where your edits and the template's touch different lines, they are
  combined. Where they touch the same lines, the file is handed back to you with conflict markers.

You don't download A and C yourself. With your license, Power Tools downloads both clean templates, named after your
project.

**It's safe to try:**

- Analysis, planning and every dry run are **read-only**.
- Changes are made only when you **apply**. They go on a new git branch (`zero-upgrade/…`), behind a backup tag
  (`zero-upgrade-backup-…`), so a single command undoes them.
- **Your source code never leaves your machine.** To download the clean templates, Power Tools sends aspnetzero.com
  only your license key and a few facts about your project: its name, UI type and version.

---

## 2. Before you start

Check these before your first run:

- [ ] **.NET 10 SDK** is installed. Power Tools needs it.
- [ ] **git** is installed and your project is a **git repository**.
- [ ] Your **working tree is clean**. Commit or stash everything first, because the upgrade refuses to apply changes
      on top of uncommitted work.
- [ ] You have your **ASP.NET Zero license key**. This is the NuGet API key from your aspnetzero.com account. It's
      also the part of your project's `NuGet.Config` feed URL that reads `nuget.aspnetzero.com/<key>/v3/index.json`.
      *No key?* You can point the upgrade at the two clean templates yourself instead.
- [ ] Your project **builds** on this machine. You will compare against this build later.

> **How long does it take?** The first analysis of a large project takes a few minutes, because it reads three
> complete source trees from disk. In the example, that was about 3 minutes for 12,000 files. Later runs reuse a
> cache and are much faster: under a minute for the same project.

---

## 3. Install

The upgrade comes with the Power Tools global tool. Install it from the folder that holds your project's
`NuGet.Config` (`aspnet-core`, or the project folder itself for a single-solution project), so that it supplies the
ASP.NET Zero feed:

```powershell
cd D:\Projects\Acme.Helpdesk
dotnet tool install -g AspNetZero.PowerTools
```

Already have Power Tools? Update it the same way, with `dotnet tool update -g AspNetZero.PowerTools`. Then check it:

```powershell
aspnetzero-powertools --version
aspnetzero-powertools upgrade --help
```

The upgrade is not part of the Visual Studio extension. Use the global tool for it.

> **Tip:** Run every command from **inside your project folder**. The upgrade walks up to the folder that holds
> your solution, or the one that holds `aspnet-core/`. That makes `--project` optional everywhere.

---

## 4. UI or CLI?

| Use the **UI** when… | Use the **CLI** when… |
|---|---|
| it is your first upgrade | you want to script the upgrade or run it in CI |
| you want to read side-by-side diffs | you prefer working in a terminal |
| you want to settle conflicts with a click | you already know which options you need |

Both read and write the same `.zeroupgrade/` folder in your project. For example, you can analyze in the terminal
and then resolve the conflicts in the UI.

**The steps at a glance** (in the CLI column, `upgrade` stands for `aspnetzero-powertools upgrade`):

| # | Step | In the UI | In the CLI |
|---|---|---|---|
| 1 | Sign in with your license | **License** | `upgrade login` |
| 2 | Choose the clean templates | **Templates** | `-b` / `-t`, or nothing (auto-download) |
| 3 | Check the machine's tools | **Prerequisites** | `upgrade prereqs` |
| 4 | Record a baseline build | **Validate**, with *Save as the baseline* ticked | `upgrade validate --save-baseline` |
| 5 | Compare the three folders | **Analyze** | `upgrade analyze` |
| 6 | Decide what will be automatic | **Plan** and **Rules** | `upgrade plan` (optional) |
| 7 | Read the diffs | **Review files** | the HTML report |
| 8 | Apply the changes | **Apply** | `upgrade apply --execute` |
| 9 | Settle the conflicts | **Resolve** | your editor, then `git commit` |
| 10 | Update your own C# code | **Rules**, then *Apply semantic rules* | `upgrade migrate --execute` |
| 11 | Build, test, compare | **Validate** | `upgrade validate --tests` |
| ↩ | Undo | **Apply**, then *Roll back to the last backup* | `upgrade rollback --yes` |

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
sidebar instead. Keep the terminal open while you work, and press **Ctrl+C** in it when you are done.

- Power Tools runs **on your machine only**. The `?t=…` part of the address is a token for this run. If the page
  cannot reach Power Tools, open the exact address the terminal printed; every run prints a new one.
- The upgrade works on the project open in Power Tools. Use **Switch Project** in the sidebar, or `--project
  <folder>`, to choose another.
- Already have the clean templates? Pass them in with `aspnetzero-powertools upgrade -b <base folder> -t <target
  folder>`.
- `--port 5678` picks the port, and `--no-launch` stops the browser from opening by itself.

![Power Tools with the release badge in its header](images/power-tools-upgrade-00-power-tools.png)

Power Tools points you at the upgrade from its other pages too:

- When your license reaches a newer release than your project's, the header shows a **v15.5.0 available** badge,
  and the sidebar shows the version next to **Upgrade**. Power Tools asks aspnetzero.com about it once a day.
- While an upgrade is on its branch, or planned but not applied, a band under the header says so and offers
  **Continue**.
- **Generate** asks first while your project sits on an upgrade branch with conflicts left, because the generated
  code would land on that branch.

**Finding your way around the upgrade page:**

- **Left rail:** the ten steps, with the progress above them and a summary of the project and templates below. A
  green tick means a step is done. A grey step is not available yet; hover over it to see why.
- **Bottom bar:** buttons to the previous and the next step. The keyboard shortcuts are `[` and `]`.
- **Console** (very bottom): the live log of whatever is running. Click it to open or close it. The icons on its
  right copy or clear the log.
- **Top right:** *Re-analyze*, and *Cancel running job* while something runs.
- Only one operation runs at a time, and none while Power Tools generates code. If you close or reload the tab, the
  job keeps running and the page reconnects to it.

### Step 1: License

![The License step, before signing in](images/power-tools-upgrade-01-license.png)

If your project's `NuGet.Config` holds your key, Power Tools signs you in with it and you can go straight on.
Otherwise paste your **license key** (the NuGet API key from aspnetzero.com) and click **Sign in**.

Once you are signed in, a **What this license covers** card shows your current version, the version you will
upgrade to, and a button that downloads both clean templates. If the license has expired, the card says which
release it still reaches, and the upgrade goes to that one instead.

You're signed in once per machine. The CLI uses the same saved key. **Preferences → License and account** shows the
same sign-in, next to the license check that code generation uses.

> **No license key, or it cannot download your old version?** Click **Skip and point at folders myself** and give
> the two clean templates as folders in the next step.

### Step 2: Templates

![The Templates step with both clean templates chosen](images/power-tools-upgrade-02-templates.png)

The project is the one open in Power Tools (**Your project (B)**). This step chooses the two clean templates. Choose
one of two ways:

- **Get the clean templates** (when you're signed in): download both. They are generated with your company and
  project name. Check two fields first:
  - **Single-solution project** is filled in from your folders. Change it only if it's wrong.
  - **Version to use as the baseline** must be the release your project was **originally generated from**. It's
    detected from your project. Change it only if the detection is wrong.

  Downloads are cached in `~/.zeroupgrade/templates`, so each version is downloaded only once. The first download
  takes a while.
- **Or point at folders yourself:** fill in **Clean template you started from (A)** and **Clean target template
  (C)**. Use **Browse…** to pick a folder, then click **Use these folders**.

Under each field, Power Tools shows what it found there, for example `Angular 15.4.0 · Acme.Helpdesk · git clean`.
Check that the versions are the ones you expect, and that your project says **git clean**.

### Step 3: Prerequisites

![The Prerequisites step with every tool installed](images/power-tools-upgrade-03-prerequisites.png)

This step lists the tools the **upgraded** project needs (.NET SDK, Node.js, the package manager, `dotnet-ef`,
git), with the installed version beside the required one. The required versions come from the target template, so
they describe where you are going, not where you are now. Checking changes nothing on your machine.

If something is missing or too old:

- Click **Install** on its row. The row shows the exact command, where the download comes from, where it goes, and
  whether administrator rights are needed, before you click.
- Node.js is **never replaced**. The new version is installed next to your existing one, in `~/.zeroupgrade/tools`,
  and only the upgrade's own commands use it.
- Click **Check again** afterwards.

**Apply** and the semantic rules won't start while a *required* tool is missing.

### Before you upgrade: record a baseline (recommended)

Open **Validate** (step 10 in the rail) **now, before you apply anything**. Tick **Save as the baseline** and click
**Run validation**. After the upgrade, Validate compares against this run, so it can say which warnings and errors
the upgrade added and which were already there.

### Step 4: Analyze

Click **Run the analysis**. This step is read-only, and the progress appears in the console at the bottom.

![The Analyze step showing the readiness score and the change summary](images/power-tools-upgrade-04-analyze.png)

The result has three parts:

**1. Readiness score (0–100).** The score shows how much manual work to expect, and the table under it lists what
cost points.

| Score | Meaning |
|---|---|
| 90–100 | Ready to upgrade |
| 75–89 | Low, controlled intervention required |
| 50–74 | Moderate manual work required |
| below 50 | High-risk upgrade |

**2. What changed:**

| Tile | What it means |
|---|---|
| Files analyzed | Every file in the three folders |
| You changed | Files you edited compared with the base template |
| Auto-mergeable | Template changes that land without touching your edits |
| Needs a decision | Files the upgrade will not decide for you |
| High-risk conflicts | Conflicts where a wrong merge would hurt most, such as both-sides changes in authorization code or configuration |
| Generated modified | Power Tools files you edited by hand |
| Renames | Files the template moved or renamed |
| Package changes | NuGet and npm packages whose version changes |

**3. Package differences:** a table of every package, with your version and the target version.

Changed something in your project? Click **Re-analyze** at the top right.

### Step 5: Plan

![The Plan step with its options and the plan summary](images/power-tools-upgrade-05-plan.png)

The plan is the list of things **Apply** will do. Four switches control what is automatic. Leave them all on unless
you have a reason:

| Switch | When on |
|---|---|
| Three-way merge conflicts | Files you both changed are merged. Markers are left only where the edits overlap |
| Replace generated files | Power Tools output is taken from the target, because you can regenerate it |
| Update package versions | Package versions are raised, but only where you still have the base template's version |
| Apply template moves | Files the template moved are followed to their new location |

Click **Build the plan**. The summary shows how many template file changes, three-way merges and package updates
will run, and how many items are already known to need you.

### Step 6: Rules

![The Rules step listing the migration rules](images/power-tools-upgrade-06-rules.png)

Migration rules describe what each ASP.NET Zero release changed beyond its files, such as renamed APIs, new settings
and removed packages. The upgrade chains every release between your version and the target. There are three
groups:

- **Applied with Apply:** file, configuration, package and text rules. They run during Apply.
- **Semantic (after Apply):** rules that rewrite or check **your own C#**. They need a working build, so they run
  **after** Apply. See [Updating your own C# code](#after-resolving-update-your-own-c-code).
- **Handed back to you:** changes only you can judge, with what to do for each one.

Every automatic and semantic rule has a checkbox. **Untick a rule to turn it off** for this project. The choice is
saved in the plan, so Apply and later runs respect it.

### Step 7: Review files

![The Review files step showing a conflict and why ASP.NET Zero changed the file](images/power-tools-upgrade-07-review-files.png)

This is where you see exactly what will happen to each file before anything is changed.

**On the left**, the file list:

- The default filter is **Needs attention**: conflicts, possible renames, and files only you changed. Switch it to
  **All files** or to a single category.
- Filter by risk (High, Medium, Low) or by path. Press `/` to jump to the search box.
- Use `↑` and `↓` to walk through the list. Each file opens as you reach it.

**On the right**, the diff, in one of three views:

- **Yours vs target** shows your file next to the new ASP.NET Zero version.
- **What you changed** shows the clean base template next to your file, so you can recall what you customized.
- **What ASP.NET Zero changed** shows the base template next to the target, so you see the release's own change.

Unchanged regions are folded; **Show whole file** unfolds them. **Why ASP.NET Zero changed this file** lists the
ASP.NET Zero commits behind the change. The header shows the risk, the category and what the plan will do with the
file.

### Step 8: Apply

![The Apply step before the run](images/power-tools-upgrade-08-apply.png)

1. Click **Preview (dry run)** first if you want to see the result without changing anything.
2. Click **Apply on a new branch**. A confirmation shows what will happen:

   ![The Apply confirmation dialog](images/power-tools-upgrade-09-apply-confirm.png)

3. Click **Apply on a new branch** in the dialog. The console shows the progress.

If the button is disabled, the **Blocked** card above it says why. Usually the working tree is not clean: commit or
stash, then click **Check again**. Right after Power Tools is updated, the uncommitted files are often under
`aspnet-core/AspNetZeroRadTool/`: Power Tools refreshes its templates there when it opens the project. Commit them
with the rest.

**When Apply finishes:**

![The Apply step after the run, with the log open](images/power-tools-upgrade-10-apply-done.png)

- You are on a new branch, `zero-upgrade/15.4.0-to-15.5.0`, and a backup tag (`zero-upgrade-backup-…`) marks where
  you started.
- Template changes and package updates are **committed**, with your namespace applied to the template's files.
- Files that still contain conflict markers are **left out of the commit** on purpose, so `git status` shows exactly
  what is left. A note sends you to **Resolve** for them.
- **Left for you** lists every item the upgrade deliberately didn't do. Each item says what happened and what to
  do. The same list is in **Open the manual checklist** (`.zeroupgrade/manual-actions.md`).
- **Not run until these are resolved** names the steps waiting on you. For example, the build is skipped while
  conflict markers remain.
- Power Tools re-reads your project, so its header shows the new version, and refreshes its templates for it.

Some files are never merged automatically: EF Core migrations, `DbContext` classes, authentication and authorization
code, and module wiring. These are handed back for you to merge by hand, even when a merge would have worked.

Running Apply again is safe. On the upgrade branch the button reads **Apply again on this branch**: it skips what is
already done and stacks a new backup tag on top.

### Step 9: Resolve

![The Resolve step with one conflict decided as Keep both](images/power-tools-upgrade-11-resolve.png)

The Resolve step lists every file that still contains `<<<<<<<` conflict markers. Click a file to see its conflicts,
one block (hunk) at a time, with **Yours** and **ASP.NET Zero's** side by side, and the whole file in an editor
above them. A hunk's *line* link takes the editor to it.

For each hunk, choose:

- **Yours** to keep your version,
- **ASP.NET Zero's** to take the template's version, or
- **Keep both** to keep the two versions one after the other.

Clicking a choice again takes it back. In the example, the project added a `tickets` route and ASP.NET Zero added
the workflow routes in the same place, so **Keep both** is the right choice.

Then click **Save**. Only the hunks you decided are written. The rest keep their markers, so you can stop and come
back later.

- **Settle the ones that are not real disagreements** decides, in one click, every hunk where both sides are
  identical, differ only in whitespace, or were changed by one side only. Click **Save** afterwards.
- You can also resolve files in your own editor. The list is read from disk, so it updates either way. Click
  **Refresh**.
- Files that were handed back **whole**, without markers, are not in this list. The authorization files in the
  example are like this. They're listed under **Left for you** on the Apply step. Open them in your editor and carry
  the template's change into your version.

When the files are done, **commit your resolutions** with git.

### After resolving: update your own C# code

Once the project builds again, go back to **Rules**:

1. Click **Check what they would change**. This dry run lists every place in your code that a release changed under
   you.
2. Click **Apply semantic rules**. The rules rewrite what can be rewritten safely, such as moved namespaces and
   renamed types. This also runs on the upgrade branch, behind a backup tag.

Rules that can only report, such as *this method's signature changed*, show each file and line. You fix those
yourself.

### Step 10: Validate

![The Validate step comparing the upgraded project with the baseline](images/power-tools-upgrade-12-validate.png)

Tick what to run, then click **Run validation**:

| Option | What it does |
|---|---|
| Restore and build | A full rebuild, so warning counts can be compared between runs |
| Run tests | `dotnet test` across the solution. It needs the build |
| Frontend | Installs the Angular, React or MVC packages, then runs their build and lint scripts |
| Save as the baseline | Makes this run the reference for later runs. Use it **before** upgrading |

It also checks two things upgrades often break: an EF Core model snapshot that is older than the EF packages, and
service proxies that are older than the services they call.

If you saved a baseline, the result ends with a **Compared to the baseline** table. It shows the warnings, errors
and tests before and after, and a **Clean** or **Regressions** verdict.

### Undo

On the **Apply** step, the **Undo** card has **Roll back to the last backup**:

![The rollback confirmation dialog](images/power-tools-upgrade-13-rollback.png)

The dialog shows how many upgrade commits will be undone. If you made **your own commits** after the backup tag,
such as conflict resolutions, it lists them by name first, because they would be lost too. Uncommitted changes are
always discarded.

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

Resolve the markers in your editor, or run `aspnetzero-powertools upgrade` and use the **Resolve** step. Then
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

Add `--frontend` to also install and build the Angular, React or MVC front end, or `--all` for everything.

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
| `journal-*.json` | A record of each applied run |
| `baseline.json` / `validation.json` | The saved baseline and the latest validation result |
| `cache.json` | File hashes that make later analyses fast |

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

The upgrade leaves Power Tools' own files alone: `aspnet-core/AspNetZeroRadTool/` is not compared, except your
`config.json`, your entity `*.json` files and your `*.custom.txt` templates.

---

## 8. Troubleshooting

**"Blocked: git working tree" on Apply, or a preflight error in the CLI.**
Commit or stash your changes. If the uncommitted files are under `aspnet-core/AspNetZeroRadTool/`, Power Tools
refreshed its templates when it opened the project; commit them too. If the project is not a git repository yet,
run: `git init && git add -A && git commit -m "before upgrade"`.

**"The baseline cannot be downloaded."**
Your license can download the latest release but not the older one your project started from. This usually happens
when the license was bought after the project was created. Get that clean template another way and pass it with
`-b`, or choose it under **Or point at folders yourself**.

**"Could not use the key that was found."**
The key in your project's `NuGet.Config`, or the saved one, is not accepted. Sign in with the right key:
`aspnetzero-powertools upgrade login --api-key <key>`. Run `aspnetzero-powertools upgrade whoami` to see which key
is being used.

**The detected version is wrong.**
Give the right one with `--from <version>`, or in the UI's **Version to use as the baseline** field. The base
template must be the release your project was generated from.

**The first analysis is slow.**
That is normal. It reads three full source trees. Later runs use the cache. If you suspect the cache is stale, use
`--no-cache` or `aspnetzero-powertools upgrade cache clear`.

**"Skipping the build" after Apply.**
Files still contain conflict markers, and a build would fail for that reason alone. Resolve them, commit, then run
`aspnetzero-powertools upgrade validate --tests`.

**Rollback stops and lists commits.**
Those are your own commits made after the backup tag. Rolling back would delete them. Keep them, or run
`rollback --yes --force` if you really want them gone.

**"Code generation is running on this project", or "Another operation is still running."**
Power Tools runs one operation on a project at a time. The upgrade step can start once the code generation or the
other upgrade job finishes; the page notices by itself.

**You need help from support.**
Run `aspnetzero-powertools upgrade diagnostics` and attach the JSON file it writes. It contains the shape of the
upgrade, such as versions, counts and the plan. It never contains your code, your license key, or your user and
machine names. Read it before you send it.
