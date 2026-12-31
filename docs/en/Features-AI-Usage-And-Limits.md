# AI Usage and Limits

Every call to an AI service has a cost. ASP.NET Zero counts the calls of the [AI assistant](Features-AI-Assistant.md), the [AI documents](Features-AI-Documents.md), the [workflows](Features-Workflows.md) and [your own agents](Features-AI-Developing-Agents.md), and lets you limit them.

All limits are unlimited by default. Set at least a monthly token limit before you give the assistant to many users.

## Turning AI Off for an Edition

**AI assistant** (`App.Ai`) is a [feature](https://aspnetboilerplate.com/Pages/Documents/Feature-Management). It is turned on by default, so every edition has AI. To sell an edition without AI:

1. Log in as a host administrator and go to **Saas > Editions**.
2. Click **Actions > Edit** of the edition and open the **Features** tab.
3. Clear **AI assistant** and save.

To do the same for a single tenant, go to **Saas > Tenants** and click **Actions > Features** of the tenant.

The users of such a tenant do not have the **AI assistant**, **AI documents** and **AI usage** pages:

* The [permissions](Features-AI-Configuration.md#permissions) of these pages are not granted, and they are not shown when a role or a user is edited.
* The application services and the other endpoints of these pages refuse the calls.
* The documents and the conversations of the tenant are not deleted. They are there again when the feature is turned on.

What the feature does not change:

* **Host users.** They do not have an edition.
* **The Enable the AI assistant setting** of the host. It turns the assistant on for the whole application. A tenant can use the assistant only if both of them are turned on.
* **Workflows that use AI, your own agents and the MCP endpoint.** They work without this feature. The monthly token limit still applies to the workflows and to your own agents. It does not apply to the MCP endpoint: an external agent uses its own model, so ASP.NET Zero does not see its tokens. To turn off your own agent with the same feature, see [Developing AI Agents](Features-AI-Developing-Agents.md#writing-an-agent).

## Limits of a Tenant

The limits are features under the **AI assistant** feature, so you can set them for an edition or for a single tenant:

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

The page where a new tenant selects an edition shows the AI features of each edition:

| Row | Value |
|---|---|
| **AI assistant** | A check mark if the edition has AI, otherwise a cross |
| **AI tokens per month** | The limit, or **Unlimited** |
| **AI requests per user per day** | The limit, or **Unlimited** |
| **AI documents** | The limit, or **Unlimited** |

If AI is turned off for an edition, a cross is shown for its three limits too.

> The pricing table does not check the **Enable the AI assistant** setting of the host. This setting is turned off by default, but the `App.Ai` feature is turned on. So a new or upgraded application shows a check mark and **Unlimited** for every edition, even if nobody can use the assistant yet. The **Subscription** page of a tenant shows the same values.

Before your customers see this page, decide what it should show:

* If you offer AI, turn on the assistant and set the limits of each edition. [Turn AI off](#turning-ai-off-for-an-edition) for the editions that should not have it.
* If you do not offer AI, hide the four rows.

The rows are defined in the `AppFeatureProvider` class:

* To hide a row, set `IsVisibleOnPricingTable` of the feature to `false`. For the three limits, this is in the `CreateAiLimit` method.
* The text of a limit on this page is `PricingTableDisplayName`. It is shorter than the name on the **Features** tab, which also explains that `0` means unlimited. You can use this property for your own features too.
* A child feature has no value on this page if its parent is turned off. This is true for all features, not only for AI.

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

The tables have these columns for the tokens:

| Column | Meaning |
|---|---|
| **Input tokens** | All tokens that were sent to the model: the instructions, the tools, the messages and the results of the tools. |
| **Read from cache** | The part of the input tokens that the AI service read from its prompt cache. |
| **Written to cache** | The part of the input tokens that the AI service wrote to its prompt cache. Only Anthropic reports this number. |
| **Output tokens** | The tokens of the answer, with the reasoning of the model. |

The host sees the usage of all tenants, with their limits. Click a tenant to see its users:

<img src="images/features-ai-usage-host.png" alt="AI usage report of the host" class="img-thumbnail" />

The report shows tokens, not prices. The price of a token depends on your agreement with the AI service.

### Prompt Cache

Every call of the assistant starts with its tools and its instructions. The instructions are always the same, and the tools are the same for users with the same permissions. An AI service can keep this part of a prompt in a cache, so the next call is cheaper and faster. For Anthropic, this part is marked for the cache automatically. OpenAI and Google Gemini cache the beginning of a long prompt on their own.

* A token that is read from the cache costs much less than a normal input token. For Anthropic, a token that is written to the cache costs more.
* The limits count a cached token like every other input token. The cache changes your cost, not the limit of a tenant.

If **Read from cache** is `0` or very low for a model, check these reasons:

* The prompt is shorter than the minimum of the model.
* The beginning of the prompt is different in every call. See [Instructions That Change](Features-AI-Developing-Agents.md#instructions-that-change).
* The time between the calls is too long. An AI service deletes a cached prompt after a while. For Anthropic, this is five minutes after its last use.
* The users have different permissions. They get different tools, so they can not use the same cached prompt.

## Limiting the Speed

To limit the number of questions in a minute, create a [rate limiting](Features-Rate-Limiting.md) policy for the `/AiChat/Stream` address (`/App/AiChat/Stream` in the MVC project). This is independent of the limits above.

## For Developers

* The records are in the `AppAiUsageRecords` table of the host database, also for tenants that have their own database. Each call to a model is one record.
* A record has the provider, the service and the model that answered. It has the input tokens, the output tokens and the tokens of the prompt cache in separate columns. This is what you need to calculate the price of a call later.
* A record of the assistant also has the id of the conversation (`ConversationId`). If the request has a trace, the record has its id (`TraceId`), like the [audit logs](Features-AI-Assistant.md#seeing-what-the-assistant-did) of the same request.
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
