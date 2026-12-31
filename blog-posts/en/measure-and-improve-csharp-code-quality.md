**Title:** How to Measure and Improve C# Code Quality
**Description:** Which C# code metrics help and which mislead, how to add a quality gate to CI with free .NET analyzers, and a measured before and after of one bad method.

# How to Measure and Improve C# Code Quality in a Growing Codebase

![The whole solution has the score 93.2, while one method is far harder to follow than all others](/Images/Blog/code-quality-01-cover.png)

Many growing codebases have a file that nobody wants to touch. Everyone knows its name. Every change in it takes longer than planned, and every sprint somebody says "we should clean this up".

"Clean it up" is not a plan. Three questions are missing: where do we start, how do we know that it got better, and how do we keep it that way?

This article answers them with numbers. You will see which C# code metrics help and which mislead, what the free .NET analyzers can do, how to test rules that no metric can see, and how to put a quality gate into CI. Then we repair one bad method and measure it again.

## The Sample

Acme Helpdesk is a sample application for support teams. Imagine it is 18 months old. Four developers and a few AI tools have worked on it, and the file that nobody wants to touch is `TicketAppService`.

The solution has 140,151 lines of C#. Most of them come from the ASP.NET Zero template it started from. The ticket code is only about 470 lines. We wrote it for this article and put typical problems into it on purpose: a method that grew with every request, a report that queries inside a loop, an endpoint without authorization.

The code is a sample, but the measurements are real. We took them on a laptop with an AMD Ryzen 9 5900HX, Windows 11 and the .NET 11 SDK.

## What the Metrics Mean, and Where They Mislead

| Metric | What it counts | Where it misleads |
| --- | --- | --- |
| Cyclomatic complexity | Paths through a method | A long but simple `switch` looks terrible |
| Cognitive complexity | Breaks in the reading flow. Nested code counts more | It says nothing about names or wrong logic |
| Maintainability index | A mix of size, complexity and vocabulary, from 0 to 100 | Bad methods can still be green |
| Class coupling | How many other types a class uses | Classes that connect things are always high |

The first two are often treated as the same thing. They are not. Here are four methods from the sample solution:

![Cyclomatic and cognitive complexity of four methods](/Images/Blog/code-quality-02-two-measures.png)

`Transliterate` turns accented letters into plain ones. It is one `switch` with 66 paths, and you understand it in five seconds. `ChangeStatus` has fewer paths, but its conditions are nested five levels deep. If you sort by cyclomatic complexity, you repair the wrong method first. [Cognitive complexity](https://www.sonarsource.com/resources/cognitive-complexity/), a metric from Sonar, was designed for this difference.

The maintainability index needs even more care. `ChangeStatus` has an index of 31. Visual Studio shows [everything from 20 to 100 in green](https://learn.microsoft.com/en-us/visualstudio/code-quality/code-metrics-maintainability-index-range-and-meaning), so the worst method of the solution gets a green icon. Microsoft chose these limits to keep the noise low. Red means trouble. Green does not mean good.

Two rules follow from this:

- Use metrics to decide **what to read first**, not to judge people.
- Look at the list of the worst methods, not only at an average.

## Start with the Analyzers You Already Have

The .NET SDK includes rules for code metrics. They are easy to miss, because even `<AnalysisLevel>latest-all</AnalysisLevel>` [does not turn them on](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview). You have to enable each one. The same page says that these older rules might be deprecated in a future version, but today they work well.

We first enabled `CA1502` (complexity) and `CA1505` (maintainability index) with a limit of 20, and `CA1506` (coupling) with its default. The build of the application project and the projects below it gave 69 warnings. 33 of them were about Entity Framework migrations, which nobody reads or edits. That is a typical first day with analyzers, and it is the moment when many teams turn them off again.

A small setup that stops one kind of problem works better. This one is an `.editorconfig` file next to the solution:

```ini
root = true

[*.cs]
dotnet_diagnostic.CA1502.severity = error

# Lookup tables: many cases, nothing to follow
[**/{WorkflowNameNormalizer,WorkflowDraftSpecCompiler}.cs]
dotnet_diagnostic.CA1502.severity = none

[**/Migrations/*.cs]
generated_code = true
```

The limit is in a file called `CodeMetricsConfig.txt`:

```text
CA1502(Method): 35
```

And `Directory.Build.props` passes that file to every project:

```xml
<Project>
  <ItemGroup>
    <AdditionalFiles Include="$(MSBuildThisFileDirectory)CodeMetricsConfig.txt" />
  </ItemGroup>
</Project>
```

Now the build fails with exactly one error:

```text
TicketAppService.cs(140,52): error CA1502: 'ChangeStatus' has a cyclomatic
complexity of '38'. Rewrite or refactor the code to decrease its complexity below '36'.
```

A limit of 35 is not strict, and that is the idea. Choose a limit that only your worst methods break, repair those, then lower the limit.

## Test the Rules That No Metric Can See

Complexity says nothing about two problems that hurt more: a layer that uses the wrong layer, and an endpoint that anyone can call. You can check both with a normal unit test. This one works in any layered ASP.NET Core application with controllers:

```csharp
using System.Reflection;
using Helpdesk.Domain;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Xunit;

public class ArchitectureTests
{
    [Fact]
    public void Domain_does_not_know_the_layers_above_it()
    {
        var forbidden = typeof(Ticket).Assembly.GetReferencedAssemblies()
            .Select(reference => reference.Name)
            .Where(name => name is "Helpdesk.Contracts" or "Helpdesk.Api");

        Assert.Empty(forbidden);
    }

    [Fact]
    public void Every_endpoint_says_who_may_call_it()
    {
        var open =
            from controller in typeof(Program).Assembly.GetTypes()
            where controller.IsSubclassOf(typeof(ControllerBase)) && !controller.IsAbstract
            from action in controller.GetMethods(BindingFlags.Public | BindingFlags.Instance | BindingFlags.DeclaredOnly)
            where !SaysWhoMayCall(action) && !SaysWhoMayCall(controller)
            select $"{controller.Name}.{action.Name}";

        Assert.Empty(open);
    }

    private static bool SaysWhoMayCall(MemberInfo member)
        => member.GetCustomAttributes(inherit: true).Any(attribute => attribute is IAuthorizeData or IAllowAnonymous);
}
```

We ran it on a small API with both mistakes in it. The messages name the problem:

```text
Assert.Empty() Failure: Collection was not empty
Collection: ["Helpdesk.Contracts"]

Assert.Empty() Failure: Collection was not empty
Collection: ["TicketReportsController.GetSlaReport"]
```

The second test does not ask for `[Authorize]` everywhere. `[AllowAnonymous]` is fine too. It only asks that somebody made the decision and wrote it down. Minimal API endpoints and a global fallback policy are not covered by this test.

## Measure the Whole Solution

With analyzers and tests you can go a long way. What is still missing is the overview: all findings in one place, sorted by how much they matter.

ASP.NET Zero Power Tools has a Code Quality page for this, and a command that does the same:

```bash
aspnetzero-powertools quality analyze
```

It reads the solution, changes no source file, and uses no AI. The sample took about 35 seconds:

```text
Code quality of Acme.Helpdesk.Web.sln
  Overall                   93.2  A
  Design                    82.3  B
  Maintainability           95.4  A
  Architecture              99.0  A
  Reliability & Security    94.9  A
  Testability              100.0  A

  2,545 types, 140,151 lines, 2.7% duplicated, 752 findings (29 critical, 112 major)
```

![The overview with the score and what costs the most points](/Images/Blog/code-quality-03-overview.png)

The score is 93.2, an A. If you stop reading here, you learn that everything is fine. But the score is a share of the whole code, and 470 lines of trouble disappear in 140,000 lines.

The Hotspots page tells a different story. Here are the methods, sorted by cognitive complexity:

![The methods of the solution sorted by cognitive complexity](/Images/Blog/code-quality-04-methods.png)

`ChangeStatus` has a cognitive complexity of 101. The next method has 36. Now you know where to start.

The tool also knows the rules of the ASP.NET Zero architecture. It found 19 problems in or caused by our ticket code. These are the important ones:

| Finding | Where |
| --- | --- |
| Too complex, too long, nested five levels deep | `ChangeStatus` |
| Exceptions are caught and ignored, twice | `ChangeStatus` |
| The database is queried inside a loop, twice | `ChangeStatus` and the report |
| The whole table is loaded and filtered afterwards | The report |
| `.Result` blocks a thread | The report |
| Nobody said who may call the service | The report |
| The domain layer uses a DTO of the application layer | `TicketReminder` |

![The layers of the solution with two dependencies that point the wrong way](/Images/Blog/code-quality-05-layers.png)

It also missed something. The calculation of business hours exists twice in our code, once in `ChangeStatus` and once in the report. The two copies are written a little differently, and the tool did not report them as duplicates. We found that one by reading.

The other 733 findings are in code that came with the template. Start with your own code. Every template file you change makes the next [ASP.NET Zero upgrade](https://aspnetzero.com/blog/upgrade-your-aspnet-zero-project-with-power-tools) a little harder to merge.

## Repair the Small Things with One Click

Some problems have one correct repair. `throw ex;` loses the stack trace, and `throw;` keeps it. For these, the tool uses the same code fixes as the light bulb in your editor:

![A quick fix that waits for a decision, with the code before and after](/Images/Blog/code-quality-06-quick-fix.png)

What happens around the fix matters more than the fix itself. The tool works on its own git branch. After each step it measures the solution again and builds it. If the build shows a new error, the step is put back. Then it waits until you accept or reject the change, and you merge the branch yourself.

In our sample this repaired 3 findings in 2 commits. Each step took about a minute, because the whole solution is measured and built again.

## Repair the Big Method: Tests First

No standard code fix can repair `ChangeStatus`. We did it by hand, in an order that works for most methods of this kind.

**First, write down what the code does today.** We wrote 11 tests for the status change and the report before we changed a line: a ticket that is opened on Friday and closed on Monday, an important ticket without a note, a mail server that does not answer. These tests do not say what is right. They say what must not change by accident.

**Then move the rules out.** The business hours were calculated in the middle of the method, in a loop with four `if` blocks. Now they are in a small class without any dependency:

```csharp
public static double GetBusinessHours(DateTime from, DateTime to)
{
    double hours = 0;

    for (var day = from.Date; day <= to.Date; day = day.AddDays(1))
    {
        if (day.DayOfWeek is DayOfWeek.Saturday or DayOfWeek.Sunday)
        {
            continue;
        }

        var start = Max(from, day.AddHours(FirstHour));
        var end = Min(to, day.AddHours(LastHour));
        hours += Math.Max(0, (end - start).TotalHours);
    }

    return hours;
}
```

**Then give every case its own method.** What is left of the big method reads like a table of contents:

```csharp
switch (input.Status)
{
    case TicketStatus.Closed:
        await CloseAsync(ticket, input, result);
        break;
    case TicketStatus.Waiting:
        await WaitForCustomerAsync(ticket, input);
        break;
    default:
        await OpenAsync(ticket, input);
        break;
}
```

**Then repair the queries.** The report loaded all tickets, and then the team and the user of each one:

```csharp
foreach (var ticket in tickets)
{
    var team = await _organizationUnitRepository.GetAsync(ticket.OrganizationUnitId);
    var user = UserManager.GetUserByIdAsync(ticket.AssignedUserId.Value).Result;
    // ...
}
```

Now one query returns only the columns that the report shows:

```csharp
var tickets = await _ticketRepository.GetAll()
    .Where(ticket => ticket.ClosedTime >= input.StartDate && ticket.ClosedTime < input.EndDate)
    .OrderBy(ticket => ticket.Id)
    .Select(ticket => new
    {
        ticket.Subject,
        ticket.Priority,
        ticket.CreationTime,
        ticket.ClosedTime,
        Team = ticket.OrganizationUnit.DisplayName,
        AssignedTo = ticket.AssignedUser.Name + " " + ticket.AssignedUser.Surname
    })
    .ToListAsync();
```

All 11 tests passed on the new code, and we did not have to change any of them.

## Where an AI Assistant Fits

This kind of work is also a common job for AI assistants. The tool can ask one that you already use, such as Claude Code or Codex CLI. We did the repair by hand for this article, so we have no numbers for that part. But the rules around it are useful with any assistant:

- The assistant only proposes. It works in an empty folder and does not see your project, only the files of the repair.
- Nothing is sent before you allow that assistant for that project.
- The proposal must compile, and everything that other code can see must stay exactly the same.
- The result is measured again. If the score clearly falls or a new serious problem appears, the change is put back.

You may ask if code from AI tools needs its own rules. [A study of more than 500,000 Python and Java samples](https://arxiv.org/abs/2508.21634) found that AI-generated code was generally simpler and more repetitive, and that human-written code was more complex in its structure. The same study found more high-risk security problems in the AI-generated code. Our conclusion is simple: measure all code in the same way, no matter who wrote it.

## Before and After

| | Before | After |
| --- | --- | --- |
| Highest cognitive complexity in the ticket code | 101 | 4 |
| Highest cyclomatic complexity | 38 | 6 |
| Longest method, in statements | 63 | 17 |
| Findings in the ticket code | 19 | 0 |
| Database queries for a report of 100 tickets | 201 | 1 |
| Lines of ticket code | 467 | 489 |
| Score of the whole solution | 93.2 | 93.4 |

Look at the last two rows. The code did not get shorter, and the score moved by 0.2 points. If the score were our only goal, this work would look useless. For the person who has to change the ticket status next month, it is a different file.

## Keep It That Way: A Quality Gate in CI

A gate stops the build when the code gets worse. Two gates work well together, because each one catches what the other misses. This is a GitHub Actions workflow:

```yaml
name: quality
on: pull_request

jobs:
  quality:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    defaults:
      run:
        working-directory: aspnet-core
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with: { dotnet-version: 11.0.x }

      # The ABP packages and Power Tools are on this feed
      - run: dotnet nuget add source "$ASPNETZERO_NUGET_FEED" --name AspNetZero
        env:
          ASPNETZERO_NUGET_FEED: ${{ secrets.ASPNETZERO_NUGET_FEED }}
      - run: dotnet restore Acme.Helpdesk.Web.sln

      # Fails on one method that is too complex, and on the architecture tests
      - run: dotnet build Acme.Helpdesk.Web.sln --no-restore
      - run: dotnet test Acme.Helpdesk.Web.sln --no-build

      # Fails when the score of the whole solution falls
      - run: dotnet tool install -g AspNetZero.PowerTools
      - run: aspnetzero-powertools quality analyze --quiet --fail-under 93.4 --format sarif,html --output artifacts
      - uses: github/codeql-action/upload-sarif@v4
        if: always()
        with: { sarif_file: aspnet-core/artifacts/quality.sarif }
```

The first part needs no extra tool. It catches the single bad method. The second part catches the slow decline that no single rule sees. The last step shows the findings in the pull request. For private repositories, GitHub needs a Code Security license for that step.

Two details depend on your project:

- **The folder.** ASP.NET Zero has its solution files in `aspnet-core`. There are three of them, so each `dotnet` command has to name one. If your solution is in the root folder, remove the `defaults` block and `aspnet-core/` from the last line.
- **The feed.** The ABP packages of the template and Power Tools are on the ASP.NET Zero feed, not on nuget.org. The address of the feed is in `aspnet-core/NuGet.Config`. It contains your license key, and the `.gitignore` file of the template keeps `NuGet.Config` out of the repository. Save the address as a repository secret, here `ASPNETZERO_NUGET_FEED`, and add the feed before the restore.

Set the score to what you have today, and raise it when it gets better. We tried this command on our own machine with the two versions. The new code passed. The old code stopped the build with exit code 2:

```text
The overall score 93.2 is below the required 93.4.
```

Do not start with a dream number. A gate that is red on the first day is switched off on the second.

## What It Does Not Do

- **A good score does not prove that the code is correct.** Our business hours ignore public holidays, before and after the repair. No metric will tell you that.
- **It measures C# only.** TypeScript, Razor views and SQL scripts are not part of the score.
- **The limits are conventions.** Nobody can prove that 15 is good and 16 is bad. Use them to sort, not to argue.
- **It does not follow every call.** A query in a loop is found when both are in the same method. If the loop calls another method that runs the query, you have to see it yourself.
- **It checks that a permission is declared, not that it is the right one.**
- **The layer rules are those of ASP.NET Zero.** In a solution with another structure, use your own architecture tests.

## When Something Else Is the Better Choice

- **SonarQube** is the better choice for many languages, for a central server with the history of all projects, and for rules that apply only to new code.
- **NDepend** goes deeper into .NET dependencies and lets you write your own rules as queries.
- **Roslynator** and **Meziantou.Analyzer** are free analyzer packages. If you only want more rules in the editor and the build, start there.
- **NetArchTest** and **ArchUnitNET** are good when your architecture tests grow beyond the two tests above.
- **Nothing at all** is right for ugly code that works and that nobody has to change. Repair the code you touch often.

## Learn More

- [Code metrics values](https://learn.microsoft.com/en-us/visualstudio/code-quality/code-metrics-values) and [CA1502](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1502) in the Microsoft documentation
- [Measuring and improving code quality with Power Tools](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Code-Quality)
- [Getting started with Power Tools](https://docs.aspnetzero.com/aspnet-core-angular/latest/Power-Tools-Getting-Started)
- [Upgrade your ASP.NET Zero project with Power Tools](https://aspnetzero.com/blog/upgrade-your-aspnet-zero-project-with-power-tools)
