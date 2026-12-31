# Developing AI Agents

This document explains how to let the [AI assistant](Features-AI-Assistant.md) use your own application services, and how to write a new agent for your own pages and background jobs.

The agents are a part of ASP.NET Boilerplate. This document shows the common cases in an ASP.NET Zero solution. See the [AI](https://docs.aspnetzero.com/aspnetboilerplate/latest/AI) and [Agent Tools](https://docs.aspnetzero.com/aspnetboilerplate/latest/Agent-Tools) documents of the framework for all options.

## Which One Do You Need?

| You want | Do this |
|---|---|
| The assistant answers questions about your own data, such as customers or orders | [Add an application service to the assistant](#adding-an-application-service-to-the-assistant) |
| The assistant changes your data after an approval | [Add a method that changes data](#adding-a-method-that-changes-data) |
| A special query that does not have an application service | [Write a tool class](#writing-a-tool-class) |
| Different rules or another language style for the assistant | [Change the instructions of the assistant](#changing-the-instructions-of-the-assistant) |
| Hide personal data before it is sent to a model, or check every call | [Add a middleware](#middleware) |
| See the calls of the agents in your monitoring tool | [Collect the traces](#traces) |
| A button that scores, summarizes or classifies something | [Write an agent with a typed answer](#writing-an-agent) |
| Work without a user, for example every night | [Use an agent in a background job](#using-an-agent-in-a-background-job) |
| Your own chat page | [Stream an answer to your page](#streaming-an-answer-to-your-page) |

## Adding an Application Service to the Assistant

The samples in this section use the phone book application of the "Developing Step By Step" documents.

The assistant is the `AiAssistantAgent` class in the `Ai` folder of the `*.Application` project. Add your service to its `Configure` method:

```csharp
protected override void Configure(AiAgentOptions options)
{
    options.Tools
        .AddKnowledgeSearch()
        .AddAppService<IPersonAppService>(nameof(IPersonAppService.GetPeople))
        //...
}
```

This is enough for a method that reads data. A user can now ask "Which people have a Gmail address?".

* The permission, feature, tenant, validation and audit logging rules of the method are applied. A user who does not have the permission does not get the tool.
* The method must have an `[AbpAuthorize]` attribute, on itself or on its class. A method that everyone can call is never a tool.
* A method that takes or returns a file can not be a tool.
* Methods that read data are GET methods, and methods whose names start with `Get` and that have the `[HttpPost]` attribute.

A method that does not meet these conditions is not skipped. The agent throws an `AbpException` with the name of the method, so one wrong line stops the whole assistant. Ask a question on the **AI assistant** page after you change this list.

### Helping the Model to Select the Tool

The model does not see your code. It selects a tool by its name and description, and it fills the input by the names of the properties. Describe the ones that are not clear:

```csharp
[AgentTool(Description = "Gets the people in the phone book. Filter: a name or an email address.")]
public ListResultDto<PersonListDto> GetPeople(GetPeopleInput input)
```

```csharp
public class CreatePersonInput
{
    public string Name { get; set; }

    [Description("The work email address of the person.")]
    public string EmailAddress { get; set; }
}
```

`AgentTool` is in the `Abp.Application.Services` namespace and `Description` is in the `System.ComponentModel` namespace.

Two more points help to get good and cheap answers:

* **Return only what is necessary.** The whole result is sent to the AI service and counted as tokens. If a list DTO has 40 properties, write another method with a small DTO for the assistant.
* **Add only the tools that you need.** The descriptions of all tools are sent with every question. With too many similar tools, the model selects the wrong one more often.

### Adding a Method That Changes Data

A method that creates, updates or deletes data needs two things: the `[AgentTool]` attribute, and its name in the `Configure` method of the assistant.

```csharp
[AbpAuthorize(AppPermissions.Pages_Tenant_PhoneBook_CreatePerson)]
[AgentTool(Description = "Adds a person to the phone book.")]
public async Task CreatePerson(CreatePersonInput input)
{
    //...
}
```

```csharp
.AddAppService<IPersonAppService>(
    nameof(IPersonAppService.GetPeople),
    nameof(IPersonAppService.CreatePerson))
```

The user must approve every call of such a method. This can not be turned off. When the model wants to use it, the assistant stops and shows an approval card:

<img src="images/features-ai-assistant-approval.png" alt="Approval card" class="img-thumbnail" />

#### A Method That Looks Like It Reads Data

ABP decides by the HTTP verb and the name whether a method reads data. This is wrong for a method such as `GetOrCreatePerson`, because it can create a record. Set `IsReadOnly` to `false` for it:

```csharp
[AgentTool(IsReadOnly = false, Description = "Gets a person by the email address. Creates the person if it does not exist.")]
public async Task<PersonListDto> GetOrCreatePerson(GetOrCreatePersonInput input)
```

The method then needs an approval like the other methods that change data, and external agents do not get it.

Set `IsReadOnly` to `true` for the opposite case: a method that only reads data, but has `[HttpPost]` and a name that does not start with `Get`, such as `SearchPeople`.

> Never set `IsReadOnly` to `true` for a method that creates, updates or deletes data. ABP does not check what the method does. The assistant then calls it without an approval, and external agents get it too if the [MCP endpoint](#external-agents) is turned on. `AllowOverMcp = false` does not prevent this, and the `Should_Not_Change_Data_Over_Mcp` test does not find the mistake.

#### Texts of the Approval Card

Add these texts to the localization files:

```xml
<text name="AiTool_Person_CreatePerson">Add a person</text>
<text name="AiToolArgument_EmailAddress">Email address</text>
```

| Text | Name | If it is missing |
|---|---|---|
| Title | `AiTool_{Service}_{Method}` | The name of the tool is shown, for example `Person_CreatePerson` |
| Argument | `AiToolArgument_{Argument}` | The name of the argument is shown, for example `EmailAddress` |

An argument that is named `Id` becomes `{Service}Id`, for example `PersonId`.

#### Showing Names Instead of Ids

The user can not decide with "Person: 42". The `AiToolApprovalDescriber` class in the `*.Application` project shows the names of users and organization units instead of their ids. To do the same for your own records:

1. Add an array with the names of the arguments, like `OrganizationUnitArguments`. For example, `PersonId`.
2. Add a method that reads the names of these records, like `GetOrganizationUnitNamesAsync`.
3. Call it in `DescribeAsync` and use the result in `GetValue`.

A record that does not exist is shown as "42 (not found)", so the user can reject the change.

### Updating the Test

`AiAssistantAgentTools_Tests` in the test project contains a list of all tools of the assistant, and which of them need an approval. Add your tools to this list. The test fails if somebody adds a tool that changes data by mistake.

A [tool class](#writing-a-tool-class) needs two more changes in `AiAssistantAgentTools_Tests`:

1. The test does not use the real dependency injection, so it can not create your class and fails with an error. Register the class in the `CreateToolsAsync` method:

   ```csharp
   resolver.Resolve<CountNewUsersTool>().Returns(new CountNewUsersTool(
       Substitute.For<IRepository<User, long>>(),
       Substitute.For<IPermissionChecker>()));
   ```

2. A tool class is offered to every user, because it checks the permission when it runs. `Should_Not_Offer_A_Tool_That_The_User_Can_Not_Use` expects an empty list, so change it to expect only your class.

### External Agents

ASP.NET Zero also has an [MCP endpoint](https://docs.aspnetzero.com/aspnetboilerplate/latest/MCP) for external agents, such as Claude Code. It is turned off by default. External agents do not get a method that changes data, because they do not ask for an approval in your application. Set `AllowOverMcp` of the `[AgentTool]` attribute to `true` only if you accept this for the method. The `Should_Not_Change_Data_Over_Mcp` test then fails, so add the method to the test as an exception.

Add `[DisableAgentTool]` to a method or a service that must never be a tool, for example because it returns a password or a key.

## Changing the Instructions of the Assistant

The `Instructions` property of `AiAssistantAgent` is sent to the model with every question. Add your own rules to it, for example:

```text
- The customers are car dealers. Use the word "dealer" instead of "tenant".
- If the question is about an invoice, give the email address accounting@example.com.
```

Keep the existing lines about tools, approvals and the results of the tools. They protect the user from wrong or harmful actions.

Instructions are a request to the model, not a security rule. To prevent something, do not add the tool, or use a permission.

### Instructions That Change

Do not write a text that changes into `Instructions`, such as the current time or the name of the user. An AI service can cache the instructions and the tools, so the next call is cheaper. The cache is used only if this part is exactly the same as in the call before. See [Prompt Cache](Features-AI-Usage-And-Limits.md#prompt-cache).

Write such a text into `DynamicInstructions`. It is sent as a second system message, after the part that is cached. The assistant uses it for the current time:

```csharp
public override string DynamicInstructions =>
    $"The current time is {Clock.Now.ToUniversalTime().ToString("yyyy-MM-dd HH:mm", CultureInfo.InvariantCulture)} UTC.";
```

You can use the same property in [your own agents](#writing-an-agent).

## Writing a Tool Class

Write a class when there is no application service for the job, or when its result is too large. Derive it from `AiTool<TInput>` and add it to the `*.Application` project:

```csharp
public class CountNewUsersInput
{
    [Description("The number of days to look back.")]
    public int Days { get; set; }
}

public class CountNewUsersTool : AiTool<CountNewUsersInput>
{
    private readonly IRepository<User, long> _userRepository;
    private readonly IPermissionChecker _permissionChecker;

    public CountNewUsersTool(IRepository<User, long> userRepository, IPermissionChecker permissionChecker)
    {
        _userRepository = userRepository;
        _permissionChecker = permissionChecker;
    }

    public override string Name => "count_new_users";

    public override string Description => "Counts the users who were created in the last days.";

    protected override async Task<object> InvokeAsync(CountNewUsersInput input, CancellationToken cancellationToken)
    {
        await _permissionChecker.AuthorizeAsync(AppPermissions.Pages_Administration_Users);

        var startTime = Clock.Now.AddDays(-input.Days);

        return await _userRepository.CountAsync(user => user.CreationTime >= startTime);
    }
}
```

Then add it to the assistant or to your own agent:

```csharp
options.Tools.Add<CountNewUsersTool>();
```

> A tool class does not have the rules of an application service. **Check the permission yourself**, as in the sample, and check the input if it is used in a query.

If the tool changes data, override `RequiresApproval` and return `true`. On the **AI assistant** page, the user then gets the same approval card. The name of its title is `AiTool_` and the name of the tool.

> Only the **AI assistant** page has an approval card. Add the tools and the methods that change data to the assistant, not to your own agents. In your own agent, the change does not run: `PromptAsync` returns an empty `Text`, and the request is in `ApprovalRequests`. An agent with a typed answer throws an `AbpException`.

If the tool saves more than one record, do it in a [unit of work](https://aspnetboilerplate.com/Pages/Documents/Unit-Of-Work) that you begin with `TransactionScopeOption.RequiresNew`. If the tool fails, nothing is saved then, even if your own code calls the agent in a unit of work.

## Writing an Agent

An agent is a class with instructions. It can also have tools, its own models and a typed answer. Add it to the `*.Application` project. It is registered for dependency injection automatically.

This agent returns an object instead of a text:

```csharp
public class LeadScore
{
    public int Score { get; set; }

    [Description("One sentence that explains the score.")]
    public string Reason { get; set; }
}

public class LeadScoreAgent : AiAgent<LeadScore>
{
    public override string Instructions =>
        "Score the sales lead from 0 to 100. A higher score means that the customer is more likely to buy.";
}
```

Use it in an application service:

```csharp
public class ScoreLeadInput
{
    [DisableAuditing]
    public string Notes { get; set; }
}

[AbpAuthorize(AppPermissions.Pages_Leads)]
public class LeadAppService : AbpZeroTemplateAppServiceBase, ILeadAppService
{
    private readonly LeadScoreAgent _leadScoreAgent;

    public LeadAppService(LeadScoreAgent leadScoreAgent)
    {
        _leadScoreAgent = leadScoreAgent;
    }

    [UnitOfWork(IsDisabled = true)]
    public async Task<LeadScoreDto> ScoreLead(ScoreLeadInput input)
    {
        LeadScore score = await _leadScoreAgent.PromptAsync(input.Notes);

        return new LeadScoreDto { Score = score.Score, Reason = score.Reason };
    }
}
```

An answer can take many seconds. `[UnitOfWork(IsDisabled = true)]` prevents an open database transaction during this time. If you need data from the database, read it in a short unit of work before you call the agent.

The parameters of a method are written to the audit logs. `[DisableAuditing]`, in the `Abp.Auditing` namespace, leaves out the text that is sent to the model. The assistant does the same for the messages of the users.

To get a text, derive from `AiAgent` and use `answer.Text`:

```csharp
var answer = await _hrAgent.PromptAsync("How many vacation days do I have?");
var text = answer.Text;
```

What you get without extra code:

* **Models:** The agent uses the models that are selected in **Administration > Settings > AI**, with failover.
* **Limits:** The calls are counted for the [limits](Features-AI-Usage-And-Limits.md) of the current tenant and user.
* **Report:** The **AI usage** page shows the agent with its name. This is the name of the class without `Agent`, for example `LeadScore`. Override the `Name` property to change it.

The **Enable the AI assistant** setting and the [**AI assistant** feature](Features-AI-Usage-And-Limits.md#turning-ai-off-for-an-edition) of an edition are only for the pages of the assistant. Your own agents work without them, so check your own permission or feature. To use the feature of the assistant for your agent too, check it before you call the agent:

```csharp
if (AbpSession.TenantId.HasValue && !await FeatureChecker.IsEnabledAsync(AppFeatures.Ai))
{
    throw new UserFriendlyException(L("AiAssistantIsNotEnabled"));
}
```

Host users do not have features, so the code checks the feature only for a tenant.

### Options of an Agent

Override the `Configure` method to change the options:

```csharp
public class HrAgent : AiAgent
{
    public override string Instructions =>
        "You answer the questions of employees about the rules of the company. Use only the documents. If they have no answer, say so.";

    protected override void Configure(AiAgentOptions options)
    {
        options.Services.Add("openai", "gpt-6-luna").Add("anthropic");
        options.Tools.AddKnowledgeSearch();
        options.MaxOutputTokens = 1000;
    }
}
```

| Option | Description |
|---|---|
| `Services` | The services and models, in order. The names are the keys in the `Ai:Services` section. If you leave out the model, the first model of the service is used. If the list is empty, the models of the settings page are used. |
| `Tools` | The tools that the model can use. An agent without tools only knows its instructions and the prompt. |
| `DynamicInstructions` | Instructions that change often, such as the current time. See [Instructions That Change](#instructions-that-change). You can also override the property of the agent with the same name. |
| `MaxToolRounds` | How many times the model can call tools for one prompt. The default is 5. |
| `MaxOutputTokens` | The longest answer, including the reasoning of the model. Use it to limit the cost. If `PromptAsync` gets no text or an incomplete typed answer because of this limit, the model is asked once more with four times the limit, but not more than 16,384 tokens. |
| `Temperature`, `TopP` | How much the answers vary. Models that do not accept them do not get them. They are never sent to Anthropic. |
| `Timeout` | Replaces the timeout of the service. |
| `ConfigureChat` | Changes any other setting of the call. |

Use a small and cheap model for simple work, such as classifying a text, and a large model for work with many tools.

### Using the AI Documents

Call `options.Tools.AddKnowledgeSearch()` as in the `HrAgent` sample. The agent then searches the [AI documents](Features-AI-Documents.md) of the current tenant. If the tenant does not have a document that is ready, the agent does not get the tool.

To search the documents without a model that writes an answer, inject `IAiKnowledgeSearcher`:

```csharp
var matches = await _knowledgeSearcher.SearchAsync("When do I have to send my receipts?");
```

Each match contains the name of the document and the text of the part.

### Sending a File or an Image

```csharp
var answer = await _hrAgent.PromptAsync(new AiAgentRequest
{
    Prompt = "What is this?",
    Attachments = [new DataContent(bytes, "image/png")]
});
```

The selected model must support the file type.

### Remembering Previous Messages

An agent does not remember the previous prompt. Save the questions and the answers on the server, and send them with the `History` property of `AiAgentRequest`. This sample saves them in an entity of your own:

```csharp
public class HrQuestion : CreationAuditedEntity<long>, IMayHaveTenant
{
    public int? TenantId { get; set; }

    public string Question { get; set; }

    public string Answer { get; set; }
}
```

```csharp
public class AskHrInput
{
    [DisableAuditing]
    public string Question { get; set; }
}
```

```csharp
[UnitOfWork(IsDisabled = true)]
public async Task<string> Ask(AskHrInput input)
{
    var answer = await _hrAgent.PromptAsync(new AiAgentRequest
    {
        History = await GetHistoryAsync(),
        Prompt = input.Question
    });

    await _questionRepository.InsertAsync(new HrQuestion
    {
        TenantId = AbpSession.TenantId,
        Question = input.Question,
        Answer = answer.Text
    });

    return answer.Text;
}

private async Task<List<ChatMessage>> GetHistoryAsync()
{
    var userId = AbpSession.GetUserId();
    var questions = await UnitOfWorkManager.WithUnitOfWorkAsync(() => _questionRepository.GetAll()
        .Where(question => question.CreatorUserId == userId)
        .OrderByDescending(question => question.Id)
        .Take(10)
        .ToListAsync());

    return questions
        .OrderBy(question => question.Id)
        .SelectMany(question => new[]
        {
            new ChatMessage(ChatRole.User, question.Question),
            new ChatMessage(ChatRole.Assistant, question.Answer)
        })
        .ToList();
}
```

`ChatMessage` and `ChatRole` are in the `Microsoft.Extensions.AI` namespace.

> **Do not accept the history from the browser.** The agent trusts it. A user could add an answer or the result of a tool that never existed, or an approval request that the model never made, and then approve it. The browser should send only the new question.

Do not use `ConversationId` for your own agents. The conversations are for the assistant page, and your messages would be shown there as conversations of the assistant.

## Using an Agent in a Background Job

A background job does not have a user. Send the tenant and the user as arguments, and set the session before you call the agent:

```csharp
public class ScoreLeadJob : AsyncBackgroundJob<ScoreLeadJobArgs>, ITransientDependency
{
    private readonly LeadScoreAgent _leadScoreAgent;
    private readonly IBackgroundJobManager _backgroundJobManager;
    private readonly IAbpSession _session;

    public ScoreLeadJob(LeadScoreAgent leadScoreAgent, IBackgroundJobManager backgroundJobManager, IAbpSession session)
    {
        _leadScoreAgent = leadScoreAgent;
        _backgroundJobManager = backgroundJobManager;
        _session = session;
    }

    public override async Task ExecuteAsync(ScoreLeadJobArgs args)
    {
        using (_session.Use(args.TenantId, args.UserId))
        {
            try
            {
                LeadScore score = await _leadScoreAgent.PromptAsync(args.Notes);

                //Save the score...
            }
            catch (AiUsageLimitException)
            {
                await _backgroundJobManager.EnqueueAsync<ScoreLeadJob, ScoreLeadJobArgs>(args, delay: TimeSpan.FromDays(1));
            }
        }
    }
}
```

Without the session, the tokens are counted for the host instead of the tenant, the tools do not have any permission, and the documents of the tenant are not found.

A job that fails is tried again later, but not forever. By default, ABP abandons a job about two days after it is created (`BackgroundJobInfo.DefaultTimeout`). A monthly token limit can be renewed much later, and the work would be lost. This is why the sample catches `AiUsageLimitException` and creates a new job for the next day, until the limit is renewed.

> Do not use a delay of two days or more. The two days are counted from the creation of the job, so it would be abandoned at its first error.

## Handling Errors

| Exception | When | What to do |
|---|---|---|
| `AiUsageLimitException` | A [limit](Features-AI-Usage-And-Limits.md) is reached | Nothing. It is a `UserFriendlyException`, so its message is shown to the user. `LimitType` contains the limit. |
| `AiException` (`Abp.AI.Failures`) | The AI service failed, and there is no other service | Log it and show your own message. `Kind` contains the reason. |

The message of an `AiException` is for developers. Use `IAiErrorTextProvider` to get a localized text for the user:

```csharp
try
{
    LeadScore score = await _leadScoreAgent.PromptAsync(input.Notes);
    //...
}
catch (AiException exception)
{
    Logger.Warn("The lead could not be scored.", exception);

    throw new UserFriendlyException(_errorTextProvider.GetText(exception));
}
```

## Streaming an Answer to Your Page

A long answer is easier to wait for if the user sees it while it is written. Return an `AiMessageStreamResult` from a controller. Add the controller to the `*.Web.Host` project (Angular and React) or to the `Areas/App/Controllers` folder of the `*.Web.Mvc` project:

```csharp
public class HrChatInput
{
    [DisableAuditing]
    public string Question { get; set; }
}

[AbpMvcAuthorize(AppPermissions.Pages_Hr)]
[ApiExplorerSettings(IgnoreApi = true)]
public class HrChatController : AbpZeroTemplateControllerBase
{
    private readonly HrAgent _hrAgent;
    private readonly IAiErrorTextProvider _errorTextProvider;

    public HrChatController(HrAgent hrAgent, IAiErrorTextProvider errorTextProvider)
    {
        _hrAgent = hrAgent;
        _errorTextProvider = errorTextProvider;
    }

    [HttpPost]
    [EnableRateLimiting(DynamicRateLimitingExtensions.AiChatLimiterName)]
    public object Stream([FromBody] HrChatInput input)
    {
        return new AiMessageStreamResult(
            cancellationToken => _hrAgent.StreamAsync(input.Question, cancellationToken),
            new AiMessageStreamOptions { GetErrorText = _errorTextProvider.GetText });
    }
}
```

* Without `[DisableAuditing]`, the questions of the users are written to the audit logs.
* Use `object` or `Task<object>` as the return type. With `IActionResult`, an error before the stream starts is not sent as JSON.
* `EnableRateLimiting` with this policy limits a user to two answers at the same time. The assistant uses the same limit.
* In the MVC project, also add `[Area("App")]`.
* The unit of work of the action ends before the stream starts, so the database connection is not kept open. If you call `StreamAsync` in your own code, do not do it in a [unit of work](https://aspnetboilerplate.com/Pages/Documents/Unit-Of-Work).

### Reading the Stream in the Browser

The generated service proxies can not read a stream. This is the only place where the UI projects call the server with `fetch`. Each project has a reader that you can use:

| UI | Reader | Sample of a call with the needed headers |
|---|---|---|
| Angular | `readAiChatStream` in `src/app/main/ai-assistant/ai-chat-stream.ts` | `ai-chat.service.ts` in the same folder |
| React | `readAiChatStream` in `src/pages/admin/ai-assistant/ai-chat-stream.ts` | `ai-chat-client.ts` in the same folder |
| MVC | `app.streamAiChat` in `wwwroot/view-resources/Areas/App/Views/AiAssistant/ai-chat-stream.js` | The same file |

The headers contain the access token, the tenant and the language. This is how the parts are read in TypeScript:

```typescript
const response = await fetch(AppConsts.remoteServiceBaseUrl + '/HrChat/Stream', {
    method: 'POST',
    headers: this.createHeaders(),
    body: JSON.stringify({ question }),
    signal: this.abortController.signal,
});

for await (const part of readAiChatStream(response.body!)) {
    if (part.type === 'text-delta') {
        this.answer.update((answer) => answer + part.delta);
    } else if (part.type === 'error') {
        this.error.set(part.errorText);
    }
}
```

Check `response.ok` before you read the stream, as `ai-chat.service.ts` does. When the user leaves the page or clicks a stop button, call `abort()`. The connection to the AI service is then closed too, and no more tokens are used.

| Part | Meaning |
|---|---|
| `start`, `finish` | The answer starts or ends. |
| `text-start`, `text-delta`, `text-end` | The text of the answer. `delta` contains the new piece. |
| `tool-input-available` | The model asked for a tool. `toolName` contains its name. |
| `tool-output-available`, `tool-output-error` | The tool ended. The result is not sent to the browser. |
| `tool-approval-request`, `tool-output-denied` | A change waits for the user, or the user rejected it. |
| `source-document`, `source-url` | A document or a page that was used for the answer. |
| `data-conversation` | The id and the title of the conversation. Only the assistant sends it. |
| `error` | The answer failed. `errorText` can be shown to the user. |

Ignore the parts that you do not use.

The format is the [UI message stream](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol) of the Vercel AI SDK, so you can also use its packages in your own pages.

The answer is Markdown. To show it, use the `ai-markdown` file in the same folder as the reader. It shows HTML in the answer as plain text and does not load images, so an answer can not run a script or send data to another server.

## Middleware

A middleware sees every request to a model and every answer. Use it to change, check or log them in one place, for the assistant and for all of your agents. A middleware is a class that derives from `DelegatingChatClient` of Microsoft.Extensions.AI. Add it in the `PreInitialize` method of the `*.Core` module:

```csharp
var ai = Configuration.Modules.AbpAi();

ai.ModelCallMiddlewares.Add(client => new EmailMaskingChatClient(client));
```

`AbpAi` is in the `Abp.AI.Configuration` namespace.

| Collection | Runs | Use it to |
|---|---|---|
| `ModelCallMiddlewares` | For every call to a model. A question with tools has more than one call. | Change what a model receives, for example to hide personal data. |
| `AgentMiddlewares` | One time for a question, around all calls to the model and to the tools. | Check or limit a question, or measure the whole run. |

The [AI document of the framework](https://docs.aspnetzero.com/aspnetboilerplate/latest/AI#middleware) has the code of `EmailMaskingChatClient`, which hides the email addresses in the messages and in the results of the tools.

> Most of the personal data comes from the results of the tools, not from the questions. For example, the `GetUsers` tool of the assistant returns the email address and the phone number of each user. A result is a `FunctionResultContent`, so a middleware that changes only `TextContent` does not hide it. `EmailMaskingChatClient` hides only email addresses. Extend it if you also want to hide other data, such as names, phone numbers or files.

* A middleware must not change the messages that it gets. It must copy them, because the same messages are saved to the conversation.
* The model does not know what you hide. For example, if a user writes an email address in a question, the model can not give this address to a tool.
* The limits and the usage report count the tokens after the middlewares, so they count what was really sent.
* AI documents are sent to the embedding model without a middleware. Do not upload a document with data that must not leave your network.

## Traces

ABP writes a trace for every question to an agent: the run of the agent, each call to a model with its tokens, each tool, each retry and each change to the next model. It also writes the token usage and the duration of the calls as metrics. The names follow the [OpenTelemetry conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/), so tools that know these conventions can show them.

ASP.NET Zero does not collect the traces by default. To collect them, add the OpenTelemetry packages and an exporter to the `*.Web.Host` or `*.Web.Mvc` project, and add the source of ABP in the `Startup` class:

```csharp
services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddSource(AiTelemetry.SourceName)
        .AddOtlpExporter())
    .WithMetrics(metrics => metrics
        .AddMeter(AiTelemetry.SourceName)
        .AddOtlpExporter());
```

`AiTelemetry` is in the `Abp.AI.Telemetry` namespace. The sample needs the `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.AspNetCore` and `OpenTelemetry.Exporter.OpenTelemetryProtocol` packages.

* Prompts, answers and the messages of exceptions are not written to a trace, because they can contain personal data.
* The trace id of a request is saved to its [audit logs](Features-AI-Assistant.md#seeing-what-the-assistant-did) and to its usage records. So you can go from an audit log to the trace of the same request. The decision about an approval card is a separate request, so an approved change is in the trace of the decision, not in the trace of the question.

See [Telemetry](https://docs.aspnetzero.com/aspnetboilerplate/latest/AI#telemetry) in the documents of the framework for the list of the spans.

## Testing

Tests must not call a real AI service, because it costs money and the answers change. Derive your test class from `AiAssistantTestBase` in the test project. It replaces the model with a fake one, and you decide what it answers:

```csharp
public class LeadScoreAgent_Tests : AiAssistantTestBase
{
    [Fact]
    public async Task Should_Score_A_Lead()
    {
        Model.AnswerWithJson(new { score = 80, reason = "The customer has a budget." });

        LeadScore score = await Resolve<LeadScoreAgent>().PromptAsync("They want to buy this month.");

        score.Score.ShouldBe(80);
        Model.Calls[0].Prompt.ShouldBe("They want to buy this month.");
    }
}
```

| Member | Use it to |
|---|---|
| `Model.Answer(text)` | Return a text |
| `Model.AnswerWithJson(value)` | Return a typed answer |
| `Model.CallTool(name, arguments)` | Let the model call a tool. The next answer comes after it. |
| `Model.Fail(exception)` | Test an error |
| `Model.Calls` | Check what was sent to the model |

You can chain them to test a tool. The agent must have the tool, otherwise the call of the model is not answered. This agent uses the [tool class](#writing-a-tool-class) above:

```csharp
public class UserStatisticsAgent : AiAgent
{
    public override string Instructions => "You answer questions about the number of users. Use the tools.";

    protected override void Configure(AiAgentOptions options)
    {
        options.Tools.Add<CountNewUsersTool>();
    }
}
```

```csharp
[Fact]
public async Task Should_Count_The_New_Users()
{
    Model.CallTool("count_new_users", new { days = 7 }).Answer("Done.");

    var answer = await Resolve<UserStatisticsAgent>().PromptAsync("How many users are new?");

    answer.Text.ShouldBe("Done.");

    var userCount = UsingDbContext(context => context.Users.Count(user => user.TenantId == AbpSession.TenantId));
    var result = Model.Calls[1].Messages
        .SelectMany(message => message.Contents)
        .OfType<FunctionResultContent>()
        .Single();

    result.Result.ToString().ShouldBe(userCount.ToString());
}
```

Always check the `FunctionResultContent`. If a tool fails, the error is sent to the model as the result of the tool and the agent still answers, so the text of the answer does not show that the tool worked.

A fake model shows that your code works. It does not show that a real model selects the right tool. Ask a few real questions on the **AI assistant** page after you change a tool or the instructions.

## Security Checklist

* **Treat every tool as public for the model.** A text in your data, for example in a customer note, can influence what the model does next. The permissions of the user and the approval limit what can happen.
* **Do not return secrets.** Results are sent to the AI service. The `AgentToolCatalog_Tests` class fails if an application service tool returns a property with a name such as `Password`, `Secret` or `Token`. Run it after you add a tool.
* **Keep prompts out of the audit logs.** Add `[DisableAuditing]` to every input property that contains a prompt or another private text. The parameters of application services and controllers are written to the audit logs.
* **Do not remove an approval** by moving a change into a tool class without `RequiresApproval`.
* **Keep the history on the server.** Never fill `History` with messages that the browser sends. See [Remembering Previous Messages](#remembering-previous-messages).
* **Do not trust a typed answer blindly.** Check the values before you save them or use them in a decision.
* **Set a limit** before you use an agent in a loop or in a job that runs often.

Every tool call of an application service is written to the audit logs with the name of the agent and the tool, for example `Assistant: Person_CreatePerson`. For the assistant, the id of the conversation is added. The calls of tool classes and delegates are not written. If one of them changes data, write a log yourself.

## Next

* [AI Technical Reference](Features-AI-Technical-Reference.md)
