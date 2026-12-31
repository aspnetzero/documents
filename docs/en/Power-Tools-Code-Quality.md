# Measuring and Improving Code Quality with Power Tools

This guide shows how to measure the C# code of an ASP.NET Zero solution with **ASP.NET Zero Power Tools**, read the
result, and repair what it finds. Code quality has its own page in the Power Tools web UI. You can also measure from the
command line, for example in a build.

The screenshots and the terminal output come from **Acme.Helpdesk**, an ASP.NET Zero 16.1 solution with a small module of
its own for support tickets. The answers of the AI assistant in them are samples.

## Contents

1. [How it works](#1-how-it-works)
2. [Before you start](#2-before-you-start)
3. [Open the page](#3-open-the-page)
4. [Analyze: measure the solution](#4-analyze-measure-the-solution)
5. [Review: read the result](#5-review-read-the-result)
6. [Improve: repair the code](#6-improve-repair-the-code)
7. [Finish: keep it or undo it](#7-finish-keep-it-or-undo-it)
8. [In a terminal or a build](#8-in-a-terminal-or-a-build)
9. [Rules and settings](#9-rules-and-settings)
10. [What the tool writes](#10-what-the-tool-writes)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. How it works

The page has four phases:

| Phase | What happens | Changes your code? |
|---|---|---|
| **Analyze** | The solution is measured and gets a score from 0 to 100 | No |
| **Review** | You see where the code loses points, and why | No |
| **Improve** | Findings are repaired on a separate git branch, one step at a time | Only on that branch |
| **Finish** | You see before and after, then merge the branch or undo everything | You merge it yourself |

**It's safe to try:**

- **Measuring only reads your code.** It uses no AI, sends no code anywhere, and gives the same score for the same code.
- **You decide what stays.** Every repair waits for your **Accept**. **Reject** puts the files back exactly as they were.
- **Everything can be undone.** The branch (`zero-quality/…`) starts behind a backup tag (`zero-quality-backup/…`).
- **Your code leaves the machine only if you allow it.** That happens only when you ask an AI assistant for repairs, and
  the page first tells you which company the code goes to.

---

## 2. Before you start

- [ ] The **.NET 10 SDK** is installed. Power Tools needs it.
- [ ] Your solution's packages are **restored**. The page can do this for you.

To repair code, you also need:

- [ ] **git**, and a project that is a git repository with **nothing uncommitted**.
- [ ] For the larger repairs, an AI assistant on this machine that you are signed in to: **Claude Code**, **Codex CLI** or
      **Cursor CLI** (experimental). You can measure the code and run the quick fixes without one.

Only **C#** is measured. Angular, React and jQuery code is not measured yet.

---

## 3. Open the page

Code quality comes with the Power Tools global tool. It is not part of the Visual Studio extension. Update the tool from
the folder that holds your project's `NuGet.Config`, so that the ASP.NET Zero feed is used, then open the page:

```powershell
cd D:\Projects\Acme.Helpdesk\aspnet-core
dotnet tool update -g AspNetZero.PowerTools
aspnetzero-powertools quality
```

*No Power Tools yet?* See [Getting Started](Power-Tools-Getting-Started.md).

Your browser opens Power Tools on its **Code Quality** page. If Power Tools is already open, click **Code Quality** in
the sidebar. Keep the terminal open while you work.

The bar at the bottom of every phase has one button for the next thing to do.

---

## 4. Analyze: measure the solution

Click **Analyze code quality**. Acme.Helpdesk, with about 145,000 lines of C#, took 31 seconds.

![The Analyze phase after a measurement](images/power-tools-code-quality-01-analyze.png)

If packages are missing, the page offers **Restore packages** first. You can also choose **Analyze anyway**, but then some
numbers are approximate, and the result says so.

**What is measured:** every project of the solution, including the code that came with ASP.NET Zero. Migrations, generated
files, and the Migrator and mobile projects are left out. Test projects count only towards Testability.

---

## 5. Review: read the result

### Overview: start here

![The Overview tab of Review](images/power-tools-code-quality-02-overview.png)

**What costs the most** lists the reasons that take the most points off, largest first. Click **Show them** to see the
code behind a reason.

The overall score is a weighted average of five dimensions:

| Dimension | Weight | What it looks at |
|---|---|---|
| **Maintainability** | 30 | Methods that are too long or complex, too many parameters, deep nesting, duplicated code |
| **Design** | 25 | Types that do too much or depend on too much |
| **Architecture** | 25 | ASP.NET Zero's layers and conventions, for example an application service that returns an entity |
| **Reliability & Security** | 15 | Blocking async calls, queries inside loops, SQL built from strings, packages with known vulnerabilities |
| **Testability** | 5 | How many of your application and domain services your test projects use |

| Grade | A | B | C | D | E |
|---|---|---|---|---|---|
| Score | from 90 | from 75 | from 60 | from 40 | below 40 |

The score depends on **how much of the code** has a problem, not on how many problems there are. A large solution is not
punished for being large. Limits also depend on what a class is: an application service may use more types than an
entity.

From the second measurement on, the page also shows the trend.

### Findings: look at your own code

Your solution has findings from the first day, because the code that came with ASP.NET Zero is measured too. To see only
your own, type the name of your module in the search box of the **Findings** tab:

![The findings of the ticket module](images/power-tools-code-quality-03-findings.png)

Click a finding to see its code. Click a rule on the left to read why it matters and who repairs it:

| Label | Who repairs it |
|---|---|
| **Quick fix** | The tool, without AI. It is the change the light bulb in your editor would make |
| **Refactoring** | An AI assistant proposes the change, the tool checks it, and you decide |
| **Advice** | You. It is a judgement only you can make |
| **Public contract** | You. The repair would change a public API, a DTO or the database |

### The other tabs

| Tab | Use it to |
|---|---|
| **Hotspots** | Find the riskiest types and methods. Click one to see its numbers and findings |
| **Design** | See duplicated code, and whether the design has moved since the first measurement |
| **Architecture** | Check that every project uses only the layers below its own |

![The layers on the Architecture tab](images/power-tools-code-quality-04-architecture.png)

### When a finding is fine as it is

Say why in a comment above the line. The next measurement leaves the finding out. Open the finding to copy the comment:

```csharp
// zero-quality: ignore AZQ-APP-0005 one tenant at a time, by design
foreach (var tenant in tenants)
```

### Share the result

**Export**, at the top right, gives the result as an HTML report to read or send, as SARIF for code scanning, or as JSON
for a script.

---

## 6. Improve: repair the code

> **Tip:** Repair your own code first. Changes to code that came with ASP.NET Zero give your
> [next upgrade](Power-Tools-Upgrade.md) more to merge.

### Start

![What can be repaired, before an improvement starts](images/power-tools-code-quality-05-start.png)

Click **Start improving**. The tool opens a new branch from the one you are on. Leave **Build after each step** on unless
your build is very slow: it catches errors in generated code and Razor views that the quicker check cannot see.

### Step 1: quick fixes

Click **Run all quick fixes**. The tool makes the changes, measures the project again and shows you the result. Read it
and click **Accept**, or click **Reject**.

### Step 2: repairs by an AI assistant

The first time, the page tells you which company your code will go to and asks for your permission. The permission is for
this project and this assistant only, and you can withdraw it at any time.

![The page asks before any code is sent](images/power-tools-code-quality-06-allow.png)

Only the files to repair are sent, under your own account. Values that look like passwords or keys are masked first. This
is pattern matching, not a guarantee, so do not rely on it for files that hold real secrets.

Then one button asks for everything:

![One button repairs everything](images/power-tools-code-quality-07-repair-all.png)

- **Repair all** asks about every repair in one run. Six are worked on at a time. You can change that number, the model and
  the effort under **Change**.
- **Show the list** lets you pick single repairs, for example only those in your own module.
- **Add a note** tells the assistant something it should know, such as a naming convention.

A large run can take an hour or more. You don't have to wait for all of it:

- **Stop and keep** sends nothing more and keeps what has passed the checks.
- If a run ends early, because you stopped it, your plan's limit was reached or Power Tools was closed, the step says how
  many repairs were not reached. Click **Continue** to go on in the same step.

**The tool checks every proposal before you see it.** A repair is kept only if:

- the code still compiles,
- nothing public or protected has changed, so the code that uses it is not affected,
- the finding is gone and no serious new one has appeared,
- the score has not dropped by more than a tenth of a point,
- the solution still builds, when **Build after each step** is on.

If a proposal fails, the assistant is told why and may try again, three times at most.

### Read the step and decide

![A step with three repairs, and one that was not repaired](images/power-tools-code-quality-08-review-step.png)

On the left are the repairs, on the right the change in each file. Here `GetOpenTickets()` asked the database for a comment
once per ticket. Now it loads the comments of all open tickets with one query.

Untick what you do not want, then click **Accept**. Each repair becomes its own commit, so you can revert one later without
losing the others.

> **Read the changes as you would in a pull request, and run your tests before you merge.** The checks cannot tell whether
> the code still does the same thing.

**Not repaired** lists the repairs that failed, each with its reason. In the example the assistant left
`TicketEscalationManager` alone, because a person has to decide how it should behave first. These repairs are not part of
the next run. **Try again** asks about one of them once more.

---

## 7. Finish: keep it or undo it

![Before and after, in the Finish phase](images/power-tools-code-quality-09-finish.png)

- **Keep it:** run your tests, then merge the branch with the two commands the page shows. Power Tools never merges for you.
- **Undo everything:** returns to the branch you started from and deletes the improvement's branch and tag. You can do this
  until you merge the branch or start another improvement.

In a large solution, a few repairs hardly move the score. In this example 8 findings are gone and the score went from 93.1
to 93.2. Look at the number of findings too.

---

## 8. In a terminal or a build

```powershell
aspnetzero-powertools quality analyze
```

```
Code quality of aspnet-core/Acme.Helpdesk.Web.sln
  Overall                   93.1  A
  Design                    81.6  B
  Maintainability           95.5  A
  Architecture              99.2  A
  Reliability & Security    95.2  A
  Testability              100.0  A

  2,690 types, 145,464 lines, 3.2% duplicated, 787 findings (30 critical, 109 major)
```

To make a build fail when the score is too low, and still get the reports, restore the solution's packages and then run:

```powershell
aspnetzero-powertools quality analyze --quiet --fail-under 80 --format html,sarif --output artifacts
```

| Option | What it does |
|---|---|
| `--project <path>` | Measures the project in this folder. Without it, the project in the current folder |
| `--fail-under <score>` | Exits with code 2 when the overall score is lower |
| `--format <list>` | Writes the result as files too: `html`, `sarif`, `json`, or several with commas |
| `--output <folder>` | Where those files go. Without it, the project's `.zeroquality` folder |
| `--no-save` | Measures without replacing the stored result |
| `--quiet` | Prints the result only, not the progress |

| Exit code | Meaning |
|---|---|
| 0 | Measured, and the score is high enough |
| 1 | Could not be measured |
| 2 | The score is below the required one |

`aspnetzero-powertools quality report --format json` writes the stored result again, without measuring. Repairs are made in
the UI only.

---

## 9. Rules and settings

### The rules

A method or a type is reported when it is outside a limit:

| Rule | Finds |
|---|---|
| `AZQ-MNT-0001` | A method with too many paths: a cyclomatic complexity above 10 |
| `AZQ-MNT-0002` | A method that is hard to follow: a cognitive complexity above 15 |
| `AZQ-MNT-0003` | A method that is too long: more than 30 statements |
| `AZQ-MNT-0004` | A method with more than 5 parameters |
| `AZQ-MNT-0005` | Control flow nested more than 3 levels deep |
| `AZQ-MNT-0006` | A method with a low maintainability index |
| `AZQ-MNT-0007` | Duplicated code |
| `AZQ-DSN-0001` … `0006` | A type that depends on too much, does unrelated things, is too complex, inherits too deeply, takes too many dependencies, or has public fields |

ASP.NET Zero's own conventions are checked too:

| Rule | Finds |
|---|---|
| `AZQ-ARCH-0001`, `0002` | A type or a project that uses a layer above its own |
| `AZQ-DOM-0001` | An entity outside the domain layer |
| `AZQ-APP-0001` | An application service that returns or accepts an entity |
| `AZQ-APP-0002` | An application service that does not say who may call it |
| `AZQ-APP-0003`, `0004` | A blocking call on a task, and an `async void` method |
| `AZQ-APP-0005` | The database queried once for every round of a loop |
| `AZQ-APP-0006` | A message for the user that is not localized |
| `AZQ-EF-0001`, `0002` | SQL built from strings, and rows filtered after the whole table is loaded |
| `AZQ-WEB-0001`, `0002` | A controller that works with a repository, or is outside the web layer |
| `AZQ-SEC-0001` | A package with a known vulnerability |

A short list of rules from Microsoft's .NET analyzers (`CA…`), Roslynator (`RCS…`) and Meziantou.Analyzer (`MA…`) completes
them. They run inside Power Tools, so nothing is added to your project.

### zero-quality.json

On the **Analyze** page, click **Create** under **Configuration**. This makes a `zero-quality.json` beside your solution.
Commit it, so that your team and your build measure by the same rules.

```json
{
  "exclude": [ "**/Legacy/**" ],
  "disabledRules": [ "AZQ-MNT-0004" ],
  "profile": {
    "dimensions": { "testability": 10 },
    "metrics": { "cyclomatic": { "moderate": 16 } }
  },
  "gate": { "minScore": 80 }
}
```

| Setting | What it does |
|---|---|
| `exclude` | Leaves out files by path |
| `disabledRules` | Switches rules off. The Findings tab shows each rule's id |
| `profile` | Changes weights and limits. In the example Testability weighs 10 instead of 5, and a method is reported from a cyclomatic complexity of 16 instead of 11 |
| `gate.minScore` | The score `quality analyze` must reach. The Overview tab shows whether it did |

Every setting is optional. What you leave out keeps its default.

---

## 10. What the tool writes

| Where | What |
|---|---|
| `.zeroquality/` in your project | The last result, the history, and the files of the improvement. git ignores this folder |
| `.zeroquality/assistant/audit.jsonl` | One line for every request to an assistant: which files went where. Never the code itself |
| `zero-quality.json` beside the solution | Your settings. Only if you create it |
| A `zero-quality/…` branch and a `zero-quality-backup/…` tag | Only if you start an improvement. Delete them once you have merged |

---

## 11. Troubleshooting

**There is no Code Quality entry in the sidebar.**
Your Power Tools is older than this feature. Run `dotnet tool update -g AspNetZero.PowerTools`.

**Some projects show "Reduced precision".**
Their packages are not restored. Restore them on the Analyze page, then analyze again.

**"This result is from another version of Power Tools."**
Click **Measure again**. Two versions may count differently, so their results cannot be compared.

**Start improving is not available.**
The page says why. Usually there are uncommitted changes: commit or stash them, then click **Check again**.

**No assistant is ready.**
Sign in once in a terminal, for example with `claude` or `codex login`. Then open **Change** and click **Test the
connection**. The test sends none of your code.

**The run stopped after two requests in a row went unanswered.**
Often your plan's limit is reached. Wait until it resets, then click **Continue**.

**The score went down a little after a repair.**
The score is a share of the code. When dead code is removed from a healthy class, the rest weighs slightly more. A step that
costs more than a tenth of a point is put back automatically.

**"Power Tools is changing this project right now."**
Code generation or an upgrade is running. Only one of them can change the project at a time.

**Undo everything is refused.**
The page says why. With uncommitted changes, commit or stash them first. When the branch is already merged, or holds a
commit of your own, use git instead: the tool never deletes your commits.
