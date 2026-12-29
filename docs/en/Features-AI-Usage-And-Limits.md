# AI Usage and Limits

Every call to an AI service has a cost. ASP.NET Zero counts the calls of the [AI assistant](Features-AI-Assistant.md), the [AI documents](Features-AI-Documents.md), the [workflows](Features-Workflows.md) and [your own agents](Features-AI-Developing-Agents.md), and lets you limit them.

All limits are unlimited by default. Set at least a monthly token limit before you give the assistant to many users.

## Limits of a Tenant

The limits are [features](https://aspnetboilerplate.com/Pages/Documents/Feature-Management), so you can set them for an edition or for a single tenant:

| Feature | Description |
|---|---|
| **AI tokens per month** (`App.Ai.MonthlyTokenLimit`) | The number of tokens that the tenant can use in a calendar month. |
| **AI requests per user per day** (`App.Ai.DailyRequestLimitPerUser`) | The number of requests that each user can make in a day. A question is a request, and so is the decision about an approval card. See [How the Limits Work](#how-the-limits-work). |
| **Maximum number of AI documents** (`App.Ai.MaxKnowledgeDocumentCount`) | The number of documents that the tenant can upload. |

`0` means unlimited.

### For All Tenants of an Edition

1. Log in as a host administrator and go to **Saas > Editions**.
2. Click **Actions > Edit** of the edition and open the **Features** tab.
3. Enter the limits and save.

<img src="images/features-ai-edition-limits.png" alt="AI limits of an edition" class="img-thumbnail" />

### For a Single Tenant

1. Go to **Saas > Tenants** and click **Actions > Features** of the tenant.
2. Enter the limits and save. These values are used instead of the values of the edition.

### On the Pricing Table

The limits are not shown on the pricing table by default. If you sell AI usage with your editions, set `IsVisibleOnPricingTable` to `true` in the `CreateAiLimit` method of the `AppFeatureProvider` class.

## Limits of the Host

Host users do not have an edition. Their limits are in **Administration > Settings > AI > Limits of the host**. If multi-tenancy is disabled, these limits are used for all users.

## Choosing a Limit

A token is a piece of a word. How many tokens a question needs depends on its tools: the instructions, the previous messages of the conversation, the descriptions of the tools and their results are sent to the model too. This is why input tokens are usually much more than output tokens.

The best way to find a limit is to measure. Let a few users work with the assistant for a week, look at the **AI usage** page, and divide the tokens by the requests.

An example: 200 requests used 1,000,000 tokens, so a request needs about 5,000 tokens. If a tenant has 20 users and each of them asks 5 questions on 20 days of a month, it needs about 10,000,000 tokens (20 x 5 x 20 x 5,000).

## When a Limit Is Reached

The user sees which limit it is and when it is renewed:

<img src="images/features-ai-limit-reached.png" alt="The message when a limit is reached" class="img-thumbnail" />

| Limit | What stops | When it is renewed |
|---|---|---|
| AI requests per user per day | The questions of this user | At midnight (UTC) |
| AI tokens per month | All AI features of the tenant: the assistant, indexing documents, your agents and the AI steps of workflows | On the first day of the next month (UTC) |
| Maximum number of AI documents | Uploading documents. The existing ones still work. | After a document is deleted |

If a tenant needs more before the limit is renewed, increase the feature of the tenant. It is used for the next question.

## How the Limits Work

* Days and months are UTC.
* One question is one request, even if the assistant calls the model several times to use its tools. The tokens of all calls are counted.
* The decision about an approval card and **Try again** start the assistant again, so each of them is one more request. A question with one approval card is two requests. Consider this when you select a daily limit.
* An approved change is made before the model is called again. If a limit is reached at that moment, the change is made, but the user sees the message of the limit instead of an answer.
* Before a call, the expected number of tokens is reserved in the database with a single update. Two requests that arrive at the same time can not use the same tokens. After the call, the number is corrected with the real value of the AI service.
* The real length of an answer is not known before it ends, so the last answers of a month can exceed the limit a little.
* If an answer is stopped, or the AI service does not report the tokens, the number is estimated. The report shows how many calls are estimated.
* Workflows count for the monthly token limit. They keep their own call limits too.

## Usage Report

Go to **Administration > AI usage**. The report shows the last 30 days, and you can select a range of up to 366 days.

<img src="images/features-ai-usage.png" alt="AI usage report of a tenant" class="img-thumbnail" />

| Part | Meaning |
|---|---|
| Tokens of this month | How much of the monthly limit is used. It is shown if the tenant has a limit. |
| **Requests** | The questions of the users, their decisions about approval cards, and the runs of agents. |
| **Model calls** | The calls to the AI services. One request can need several calls. |
| **Failed calls** | Calls that ended with an error. The reason is in the logs. |
| **Tokens** | Input and output tokens per day. |
| **By user** | The 20 users with the most tokens. **Without a user** contains background work, such as workflows. |
| **By model** | Use this part to compare the cost of your models. |
| **By feature** | AI assistant, AI documents, workflow agents, workflow design assistant, and each of your own agents. |

The host sees the usage of all tenants, with their limits. Click a tenant to see its users:

<img src="images/features-ai-usage-host.png" alt="AI usage report of the host" class="img-thumbnail" />

The report shows tokens, not prices. The price of a token depends on your agreement with the AI service.

## Limiting the Speed

To limit the number of questions in a minute, create a [rate limiting](Features-Rate-Limiting.md) policy for the `/AiChat/Stream` address (`/App/AiChat/Stream` in the MVC project). This is independent of the limits above.

## For Developers

* The records are in the `AppAiUsageRecords` table of the host database, also for tenants that have their own database. Each call to a model is one record.
* The limits are checked with the `AppAiUsageCounters` table. Do not change it by hand.
* Your own agents are counted automatically. You do not need to write code for the limits.
* To use the numbers in your own page or invoice, inject `IAiUsageReader`:

```csharp
var usage = await _usageReader.ReadTenantAsync(tenantId, fromUtc, toUtc);
```

`usage` contains the figures per day, model, feature and user. `ReadAllAsync` returns the figures of all tenants.

* To calculate the limits in another way, for example with extra tokens that a tenant bought, implement `IAiUsageLimitProvider` and replace the default one in the `PreInitialize` method of the `*.Application` module:

```csharp
Configuration.ReplaceService<IAiUsageLimitProvider, MyAiUsageLimitProvider>(DependencyLifeStyle.Transient);
```

You can also derive from `AiUsageLimitProvider` and override its `GetAsync` method. `0` means unlimited here too.

## Next

* [Developing AI Agents](Features-AI-Developing-Agents.md)
