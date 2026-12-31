**Title:** How to Control LLM Costs per Tenant, Plan and User
**Description:** What one AI question really costs, why request limits do not protect your bill, and how to choose token limits for the plans of a multi-tenant SaaS.

# How to Control LLM Costs in a Multi-Tenant SaaS: Limits per Tenant, Plan and User

You added an AI assistant to your product and included it in every plan. The budget for December was $120. On December 8, $77 of it is gone, and $70 went to one of your four customers.

![Without limits one customer uses most of the budget, with limits the highest bill is known](/Images/Blog/llm-costs-01-cover.png)

This is the usage report of that week:

![Tokens of the first week: Contoso Logistics 16 million, the other three tenants 1.4 million together](/Images/Blog/llm-costs-02-first-week.png)

The four companies are made up, and we generated the data of this report. The pattern does not need much imagination: hosting costs grow slowly with your customers, but AI costs grow with every question, and one person can ask a lot of them.

This post is for the person who pays the invoice. It shows what a question costs, which limits help, how to choose the numbers, and how to put them into your plans. There is one short piece of code, because one common mistake makes every limit useless.

## What Does One Question Cost?

AI services charge for tokens. A token is a piece of a word. You pay for the tokens that you send (input) and for the tokens that you receive (output).

We asked the assistant of a small help desk application real questions and wrote down the tokens. The model was Claude Opus 5.6, with the [list price](https://platform.claude.com/docs/en/about-claude/pricing) of December 2026: $4 for a million input tokens and $20 for a million output tokens.

| Question | Tokens | Cost |
|---|---|---|
| "Who works in the Hardware team?" | 3,345 | 1.5 cents |
| "Which tickets are due tomorrow?" | 3,979 | 2.1 cents |
| "How long is the warranty for a controller?" (answered from documents) | 5,322 | 2.4 cents |
| "Which tickets are due tomorrow?", as the seventh question of a conversation | 27,543 | 11.3 cents |

Look at the second and the last row. It is the same question from the same person, and it costs five times as much.

### Why the Same Question Gets More Expensive

A model has no memory. To make a conversation possible, the application sends the earlier questions, the answers and the data that was found again with each new question. We asked the same ten questions twice, first in one conversation and then in ten new ones:

![In one conversation the seventh question needs 27,543 tokens, in a new conversation 3,979](/Images/Blog/llm-costs-03-conversation.png)

The line falls after the seventh question because the last three answers were already in the conversation. The assistant did not have to look anything up, so it called the model once instead of twice. Each question still needed about 14,000 tokens.

All ten questions cost 61 cents in one conversation and 24 cents in ten. Nobody did anything wrong in the first case. The user just never clicked "New conversation".

### What a Prompt Cache Changes

Many AI services can keep the beginning of a prompt in a [cache](https://platform.claude.com/docs/en/build-with-claude/prompt-caching). If the next call starts with exactly the same text, that part is read from the cache and costs less. Some services do this on their own. For others, the application has to mark the part.

With Claude Opus 5.6, a million tokens from the cache cost $0.20 instead of $4. Writing them to the cache costs $5, and by default they stay there for five minutes after the last use. So the cache helps with text that is sent again soon: the instructions, the descriptions of the tools and, if your application marks them, the earlier messages of a conversation.

We asked the assistant to assign a ticket. This took three calls to the model, with 6,446 input tokens and 255 output tokens. The first call wrote 1,408 tokens to the cache, and the other two calls read them. The cost was 2.2 cents instead of 3.1.

A cache makes these tokens cheaper, but it does not make them fewer. All other amounts in this post are without a prompt cache.

## Why a Request Limit Is Not Enough

The first idea is usually a limit such as "50 questions per day". It is easy to explain, and you should have one. But it does not protect your bill, because the questions in our test needed between 2,513 and 27,543 tokens. The same 50 questions can cost less than one dollar or more than five.

You need more than one limit, because there is more than one problem:

| Limit | The problem that it solves |
|---|---|
| Tokens per month for each customer | Your invoice. This is the limit that decides how much you can lose. |
| Questions per day for each user | One person who uses up the month for all colleagues. |
| Number of documents for each customer | Somebody uploads the whole archive, and [every document costs tokens](https://aspnetzero.com/blog/chat-with-company-documents-in-dotnet-sql-server-2025) before the first question. |
| Requests per minute | A script or an error in a loop. This is normal rate limiting, not a budget. |

In our first week, the second limit would have been the important one. The details of Contoso show that it was not the company, but one person with 706 questions in five working days:

![One user of Contoso used 14.9 million of the 16 million tokens](/Images/Blog/llm-costs-04-one-user.png)

With 50 questions per day, it would have been 250. Before you set the limit, ask what this person does. It can be misuse. It can also be your best example of what the assistant is good for.

## The Mistake That Makes a Limit Useless

Many limits are written like this:

```csharp
var used = await GetUsedTokensAsync(tenantId, month);

if (used + expectedTokens > limit)
{
    return LimitReached();
}

var answer = await AskModelAsync(question); // takes some seconds
await AddUsedTokensAsync(tenantId, month, answer.TotalTokens);
```

It works in every test with one user. But the answer takes seconds, and all questions that arrive in these seconds read the same old number. We sent 60 requests at the same time, with 5,000 tokens each and a limit of 100,000. Twenty of them should pass. The model was replaced by a pause of one second:

| Method | Allowed | Tokens used |
|---|---|---|
| Check first, add later | 60 of 60 | 300,000 |
| Reserve first, correct later | 20 of 60 | 100,000 |

Five runs gave the same result each time. The second method reserves the tokens before the call. The check and the reservation are one `UPDATE` statement, so two requests can not take the same tokens:

```csharp
using Microsoft.EntityFrameworkCore;

[PrimaryKey(nameof(TenantId), nameof(Month))]
public class TokenUsage
{
    public int TenantId { get; set; }
    public required string Month { get; set; } // "2026-12"
    public long Used { get; set; }
    public long Reserved { get; set; }
}

public class UsageContext(string connectionString) : DbContext
{
    public DbSet<TokenUsage> TokenUsages => Set<TokenUsage>();

    protected override void OnConfiguring(DbContextOptionsBuilder options) => options.UseSqlServer(connectionString);
}

public class TokenBudget(UsageContext db)
{
    public async Task<bool> TryReserveAsync(int tenantId, string month, long tokens, long limit)
    {
        var rows = await db.TokenUsages
            .Where(usage => usage.TenantId == tenantId && usage.Month == month)
            .Where(usage => usage.Used + usage.Reserved + tokens <= limit)
            .ExecuteUpdateAsync(setters => setters
                .SetProperty(usage => usage.Reserved, usage => usage.Reserved + tokens));

        return rows == 1;
    }

    public async Task SettleAsync(int tenantId, string month, long reserved, long used)
    {
        await db.TokenUsages
            .Where(usage => usage.TenantId == tenantId && usage.Month == month)
            .ExecuteUpdateAsync(setters => setters
                .SetProperty(usage => usage.Reserved, usage => usage.Reserved - reserved)
                .SetProperty(usage => usage.Used, usage => usage.Used + used));
    }
}
```

Call `TryReserveAsync` before each call to the model, and `SettleAsync` with the real number after it. If you are not the developer of your product, ask your developers one question: "What happens when 60 people ask at the same moment?"

Three details are easy to forget. The row of a new month must exist before the first reservation. An answer that the user stops still costs money, so it must be counted. And if the server restarts during a call, something must release the old reservation.

## How to Choose the Numbers

Do not guess. Record the tokens for a week or two without a limit, with a few real users, and divide the tokens by the questions.

In our test, a question needed about 5,000 tokens. For a customer with 20 users who each ask 5 questions on 20 days of the month:

20 users x 5 questions x 20 days x 5,000 tokens = **10 million tokens per month**

If the same people keep one conversation open, as in the blue line of the chart, a question needs about 14,000 tokens, and the result is 29 million. That is why you should measure your own users.

Now the useful part. A monthly token limit turns an open bill into a number that you know in advance. For 10 million tokens with our mix of 95% input and 5% output, without a prompt cache:

| Model | List price per million tokens (input / output) | 10 million tokens |
|---|---|---|
| Claude Opus 5.6 | $4 / $20 | $48 |
| Claude Sonnet 5.6 | $2 / $10 | $24 |
| Claude Haiku 5.5 (prompts up to 100,000 tokens) | $0.10 / $0.50 | $1.20 |

This table compares prices, not quality. Another model can need more tokens for the same answer, or give a worse one. In our [post about permissions](https://aspnetzero.com/blog/ai-assistant-with-user-permissions-in-dotnet), the small model made a mistake that the large one did not make. Test your own questions before you change the model for the price.

## From Limits to Plans

Put the limits into the plans that you already sell. An example with the numbers from above:

| | Standard | Business |
|---|---|---|
| Tokens per month | 10 million | 50 million |
| Questions per user per day | 50 | 200 |
| Documents | 100 | 1,000 |
| AI cost if everything is used (Claude Opus 5.6) | about $48 | about $240 |

Compare the last row with the price of the plan. If Standard costs $99 a month, the AI alone can take half of it. It is better to find this out in a table than on an invoice.

Some decisions are not technical:

- **Do not sell tokens to people who do not know the word.** "About 2,000 questions per month" is clearer than "10 million tokens". Say "about", because the number depends on the conversations.
- **Say what happens at the limit.** The rest of the application must continue to work. The message should say which limit was reached and when it is renewed.
- **Have an answer ready for the customer who needs more this month.** Raising a number for one customer should take a minute, not a release.

## The Same Limits in ASP.NET Zero

[ASP.NET Zero](https://aspnetzero.com) 16.1 contains an AI assistant and these limits. They are features of an edition, like the maximum number of users:

![The AI limits in the features of the Standard edition](/Images/Blog/llm-costs-05-plan-limits.png)

The limits belong to the **AI assistant** feature. Clear it to sell a plan without the assistant, its documents and the usage report. Workflows that use AI continue to work.

`0` means unlimited, and this is the default. Set a monthly limit before you give the assistant to your customers. A value for a single tenant replaces the value of its edition.

One of our test users had already asked more than 50 questions that day. After we saved the limit, her next question was refused:

![The message says that 50 requests are allowed in a day and when the limit is renewed](/Images/Blog/llm-costs-06-limit-reached.png)

We raised the limit for this tenant to 200, and the same question was answered without a new login or a restart.

The tables at the start of this post are from the usage report. The host sees all tenants and can open one of them to see its users, models and features. The administrator of a tenant sees the same for their own company, with the used part of the month. The tokens are reserved with a single update, as in the code above.

The report also shows how many input tokens were read from the prompt cache and written to it. For Anthropic, the assistant marks its tools and its instructions for the cache, but not the messages of the conversation. In our screenshots, both columns are 0 because the generated data does not contain cached tokens.

The report shows tokens and not prices, because your price depends on your contract. If you want an amount, a few lines are enough:

```csharp
var usage = await _usageReader.ReadTenantAsync(tenantId, fromUtc, toUtc);

// prices: US dollars per million tokens, from your own contract
var cost = usage.Models.Sum(model =>
{
    var price = prices[model.Key.ModelName];
    var normalInput = model.InputTokens - model.CachedInputTokens - model.CacheCreationInputTokens;

    return (normalInput * price.Input +
            model.CachedInputTokens * price.CacheRead +
            model.CacheCreationInputTokens * price.CacheWrite +
            model.OutputTokens * price.Output) / 1_000_000m;
});
```

`InputTokens` contains the tokens of the cache too, so the code subtracts them before it uses the normal price.

Long conversations have a limit too. By default, the assistant sends the last 50 messages, including the results of its tools. A developer can lower this number with `MaxHistoryMessages`. The assistant then costs less and forgets earlier.

## What It Does Not Do

- **It limits tokens, not money.** In the prices above, an output token costs five times as much as an input token, and a token from a prompt cache costs much less. All of them count as one. If you change the model, check your limits again.
- **It can exceed the limit a little.** Nobody knows the length of an answer before it ends. The last answers of a month can go over the limit.
- **It sends no warning before the limit.** The administrator of the tenant sees the used part on the report page, but gets no e-mail at 80%.
- **It uses UTC.** For a customer in California, the new day starts in the afternoon.
- **It does not make long questions fair.** The daily limit counts questions. Only the monthly limit knows how large they were.

## When Something Else Is the Better Choice

- **Only your own employees use the AI:** a monthly [spend limit](https://platform.claude.com/docs/en/api/rate-limits) in the account of the AI service can be enough. It stops everyone at the same time, which is a problem with paying customers.
- **Many applications share the same models:** a gateway is a better place for the limits. [Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/llm-token-limit-policy) can limit the tokens for each key, and [LiteLLM](https://docs.litellm.ai/docs/proxy/users) has budgets in dollars for teams and users. Your application still has to explain the refusal to the user.
- **Your customers want no limit:** charge for the usage, for example with [usage-based billing in Stripe](https://docs.stripe.com/billing/subscriptions/usage-based). Then you need the numbers of this post for the invoice instead of the limit.

Start with the report, not with the limit. Two weeks of real numbers answer most of the questions in this post. In our example, three of the four customers used less than a tenth of the Standard plan in the first week. The limit is for the fourth one.

## Learn More

- [AI Usage and Limits](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-AI-Usage-And-Limits): All limits, the report and the interfaces for developers.
- [AI Configuration](https://docs.aspnetzero.com/aspnet-core-angular/latest/Features-AI-Configuration): AI services, models and permissions.
- [ExecuteUpdate and ExecuteDelete](https://learn.microsoft.com/en-us/ef/core/saving/execute-insert-update-delete): The EF Core feature that the reservation uses.
