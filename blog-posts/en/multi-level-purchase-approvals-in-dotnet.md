**Title:** Multi-Level Approval Workflow in .NET Without Hard-Coding
**Description:** Build a purchase approval workflow in .NET with amount limits, quorum, due dates and escalation, then change a limit while requests are still running.

# Multi-Level Purchase Approvals in .NET Without Hard-Coding the Rules

"Anything over 1,000 also goes to finance" takes one `if` statement. The trouble starts later, when finance raises that limit to 2,500 while a dozen requests are still waiting for a decision.

Which rule applies to those requests, the old one or the new one? Most hand-written approval code has no good answer. The rule lives in the code, and only one version of the code is running.

This post builds the purchase approval process of Contoso Logistics, a made-up company. We start with plain C# to see where it gets stuck and how to fix the design. Then we build the same process in a visual workflow designer, change the limit while requests are running, and look at what happens to them.

![Two purchases of 1,800 take different routes because they started on different versions of the workflow](/Images/Blog/purchase-approval-01-cover.png)

## The Process

| Amount | Who approves |
|---|---|
| Up to 1,000 | Team lead |
| Over 1,000 | Team lead, then finance |
| Over 10,000 | Team lead, then finance, then two of the three directors |

There are two more rules, the kind that people remember a week after the first release:

- Finance has two business days. After that, a finance manager should see the request too.
- Nobody approves their own purchase.

## The Version Everyone Writes First

A status field and a `switch` cover the table above in a few minutes:

```csharp
public static void Approve(PurchaseRequest request, string role)
{
    switch (request.Status)
    {
        case PurchaseStatus.WaitingForTeamLead when role == "TeamLead":
            request.Status = request.Amount > 1000
                ? PurchaseStatus.WaitingForFinance
                : PurchaseStatus.Approved;
            break;

        case PurchaseStatus.WaitingForFinance when role == "Finance":
            request.Status = request.Amount > 10000
                ? PurchaseStatus.WaitingForDirectors
                : PurchaseStatus.Approved;
            break;

        case PurchaseStatus.WaitingForDirectors when role == "Director":
            request.Status = PurchaseStatus.Approved;
            break;

        default:
            throw new InvalidOperationException("You cannot decide on this request now.");
    }
}
```

It is short, easy to read, and it sends 800, 1,800 and 24,000 down the right path. Here is where it gets stuck:

1. **Two of three directors.** A single status value cannot count votes. You need a table of decisions.
2. **Nobody answers.** Nothing in this code runs when a person does nothing. You need a background job that knows about due dates and weekends.
3. **The limit changes.** Someone has to edit the code, test it and deploy it.
4. **The limit changes while requests are waiting.** This is the quiet one. The amount is compared when somebody clicks Approve, not when the request is submitted. Deploy the new limit, and last week's request for 1,800 skips finance without anyone deciding that it should.

Moving the number to `appsettings.json` or a settings table solves the third problem and makes the fourth one worse. The rule can now change in the middle of a request, and there is not even a deployment to look back at.

## Fix the Design Before You Choose a Tool

Treat the approval rules as data that has a version, and let each request remember the version it started with:

```csharp
public record ApprovalLevel(decimal Above, string Role, int RequiredApprovals = 1);

public record ApprovalPolicy(int Version, IReadOnlyList<ApprovalLevel> Levels)
{
    public IEnumerable<ApprovalLevel> LevelsFor(decimal amount) =>
        Levels.Where(level => amount > level.Above).OrderBy(level => level.Above);
}

public class PurchaseRequest
{
    public decimal Amount { get; init; }

    // Set once, when the request is submitted. Never updated afterwards.
    public int PolicyVersion { get; init; }
}
```

Now the two limits can exist side by side:

```csharp
var v1 = new ApprovalPolicy(1, [new(0, "TeamLead"), new(1000, "Finance"), new(10000, "Director", 2)]);
var v2 = new ApprovalPolicy(2, [new(0, "TeamLead"), new(2500, "Finance"), new(10000, "Director", 2)]);

v1.LevelsFor(1800); // TeamLead, Finance
v2.LevelsFor(1800); // TeamLead
```

This is worth doing even if you never touch a workflow engine. If your process has one or two levels and changes once a year, a versioned policy and a table of decisions may be all you need.

Workflow engines face the same problem. Microsoft's guide for Durable Functions has [a whole page on versioning](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-versioning), because code changes can break the orchestrations that are already in flight.

### Five Questions to Settle First

Whatever you build with, get answers to these before you write code:

1. When a rule changes, what happens to the requests that are already running?
2. Does exactly 1,000 go to finance, or only 1,000.01?
3. Who decides when the approver is away?
4. Who approves the approver's own request?
5. If a request is sent back and the amount changes, do the earlier approvals still count?

## The Same Process in a Workflow Designer

The policy class does not give you an inbox, reminders, a history, or a way for finance to try a change before it goes live. That is usually the point where a team starts looking for a workflow engine.

We will use the workflow and approval builder in [ASP.NET Zero](https://aspnetzero.com/), a commercial starting point for .NET business applications that comes with its source code. The builder has been part of it since v15.5. Everything below was run on v16.0.0 with the Angular UI.

![The purchase request workflow: lead approval, a check for finance, finance approval, a check for directors, and director approval](/Images/Blog/purchase-approval-02-flow.png)

The form has four fields: **Item**, **Supplier**, **Amount** and **Justification**. Amount uses the **Money** field type, so conditions can compare it as a number. The steps after the form are:

| Step | Type | Setting |
|---|---|---|
| Lead approval | Approval | Role: Team Leads |
| Finance needed? | Condition | Branch "Over 1,000": Amount, Greater than, 1000 |
| Finance approval | Approval | Role: Finance, with a service level |
| Directors needed? | Condition | Branch "Over 10,000": Amount, Greater than, 10000 |
| Director approval | Approval | Role: Directors, two approvals required |

The **Otherwise** output of both conditions goes straight to **Approved**. Every approval step has two more outputs: **Rejected** closes the request, and **Changes requested** sends it back to the form. After a request is sent back and submitted again, it starts over at the lead approval, which answers question five.

This post covers only the settings that matter for this process. If the designer is new to you, [the leave request tutorial](https://aspnetzero.com/blog/build-your-first-approval-workflow-in-aspnet-zero) goes through the basics, including roles and permissions.

### Two of Three Directors

On the **Behaviour** tab of the director approval, set **Decision policy** to **A quorum must approve** and **Required approvals** to 2.

We sent a purchase of 24,000 through the whole flow. After the first director approved, the request stayed at the director step. After the second one, it was approved, and the task disappeared from the third director's inbox.

### Two Business Days, Then a Finance Manager

The limit and the deadline are both plain settings on a step:

![The condition for amounts over 1,000 and the service level of the finance approval](/Images/Blog/purchase-approval-03-settings.png)

The service level is entered in minutes. The default business calendar is Monday to Friday, 09:00 to 18:00, so one business day is 540 minutes and two are 1,080. In our run, a request that reached finance on Monday at 12:14 was due on Wednesday at 12:14.

When the task is overdue, the finance manager is added to it. The original approver keeps the task, so whoever is first can decide.

To see this without waiting for two days, we published a copy of the workflow with short times: due in 3 minutes, a reminder after 1 minute, and escalation 1 minute after the due time.

| Time | What happened |
|---|---|
| 12:10:52 | Finance received the task |
| 12:12:31 | Finance received a reminder |
| 12:14:31 | The task was marked as overdue |
| 12:15:31 | The finance manager received the task as well |

Each event came a little late because timers are checked once a minute. For deadlines measured in days, that does not matter.

One detail to know: **Escalate after** is counted in ordinary minutes from the due time, not in business minutes.

## Try the Rule Before Anyone Uses It

The **Simulation** tab runs the draft with sample answers and creates no real request. This is the path for a purchase of 1,800:

![Simulation of a purchase of 1,800: the path goes through finance and skips the directors](/Images/Blog/purchase-approval-04-simulation.png)

The result also lists who would receive each task. Run it once for every row of your approval table: we used 800, 1,800 and 24,000. Simulation does not apply the business calendar, and it says so. The 1,080 minutes are shown as 18 hours from now.

**Then run it once more with an approver as the requester.** At first, our Team Leads role had only one person in it. When that person was the requester, the simulation warned that no assignee resolves for the step.

We submitted that request anyway, and it stopped with the status **Needs attention**. Approving your own request is denied by default, and there was nobody else to ask. With a second team lead in the role, the same request went to that person only. Give every approval role at least two people.

## Change the Limit While Requests Are Running

Now back to the question from the beginning. Emma asks for barcode scanners for the Leeds warehouse, for 1,800. Her request starts on version 1 and waits for the team lead.

Then finance raises the limit. We open the workflow in the designer, change **1000** to **2500** in the condition, rename the branch to "Over 2,500", and select **Save and publish**. This creates version 2. Nothing is deployed.

Emma submits the same purchase for the Bristol warehouse, also for 1,800. Then the team lead approves both requests.

| Request | Amount | Started on | After the team lead approved |
|---|---|---|---|
| Barcode scanners for Leeds | 1,800 | v1 | Waiting for finance |
| Barcode scanners for Bristol | 1,800 | v2 | Approved |

![The list of requests: Bristol is approved, Leeds is in progress at the finance approval](/Images/Blog/purchase-approval-05-requests.png)

The Leeds request was approved by the team lead **after** the new limit was published, and it still went to finance. It finishes under the rules it started with.

The version history shows the same thing from the administrator's side. Version 1 is retired, so nobody can start a new request on it, but it still has one active request:

![Version history: v1 is retired with one active request, v2 is published, and the comparison shows that the condition changed](/Images/Blog/purchase-approval-06-versions.png)

**Compare** tells you which step and which setting changed, but not the old and new values. Open each version read-only to see those. Months later, when someone asks why finance signed off on a purchase of 1,800, this is where the answer is.

If you want running requests to follow the new rule, the host administrator can allow them to be migrated to a newer version. That is off by default.

## What It Does Not Do

- **It is not a NuGet package.** The builder is part of ASP.NET Zero. You cannot add it to an existing application that was built on something else.
- **There is no screen for managers.** You can assign a task to the requester's manager, but you have to fill in who manages whom from your own code. That is why we used roles.
- **Conditions read form fields and workflow variables.** They do not query your tables. A rule such as "over the remaining budget of the department" needs extra work to bring that number into the workflow.

## When Something Else Is the Better Choice

- **One or two levels that rarely change:** the versioned policy class above. It is less to learn and less to maintain.
- **Processes made of code rather than decisions,** such as calling services, retrying and compensating: a general workflow engine. [Elsa](https://github.com/elsa-workflows/elsa-core) is open source, runs inside your .NET application and has its own visual designer. If you are already on ASP.NET Zero, we have [a guide for using Elsa v3 with it](https://aspnetzero.com/blog/how-to-integrate-elsa-v3-with-aspnet-zero-part-1).
- **People making decisions, with rules that change often:** a designer with versions, an inbox and deadlines, like the one in this post.

Whichever you choose, store the version of the rules on every request. It is one integer on day one, and very hard to reconstruct later.

## Learn More

- [Workflow Designer](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Workflows-Designer): Every step type and setting, simulation and versions.
- [Requests and Approvals](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Workflows-Requests-And-Approvals): The inbox, requesting changes and delegating tasks.
- [Workflow Administration](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-Workflows-Administration): The business calendar, settings and permissions.
