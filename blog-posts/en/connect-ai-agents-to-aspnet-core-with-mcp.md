**Title:** Connect AI Agents to Your ASP.NET Core App with MCP
**Description:** Let Claude Code and VS Code use your .NET application through MCP, signed in as the user and limited to what that user may see. Working C# code, measured.

# Let AI Agents Use Your ASP.NET Core App, Signed In as the User

The request comes from a customer's developer, not from their security team: "Can we connect our AI agent to your application?"

Their people already work in Claude Code or Visual Studio Code. They want to ask "Which of our tickets are still open?" or "Who changed this user's roles last week?" there, without opening your application. The protocol for that is the [Model Context Protocol](https://modelcontextprotocol.io), MCP.

This is a different problem from an [AI assistant inside your application](https://aspnetzero.com/blog/ai-assistant-with-user-permissions-in-dotnet). There, you choose the model and you can ask the user before anything changes. Here, the agent belongs to the user. It runs on their computer, with a model you did not choose, and you can not ask anyone anything.

This post builds an MCP endpoint for a small help desk in plain ASP.NET Core, first the way most people start and then the way it should work, and measures both. Then we look at the MCP endpoint of ASP.NET Zero 16.1.

![An agent on the user's computer signs in as the user and sees only what that user may see](/Images/Blog/mcp-01-cover.png)

## How an Agent Uses Your Application

An MCP server offers *tools*: functions with a name, a description and a JSON schema for their arguments. The agent asks for the list, gives it to the model, and the model decides which tool to call and with which arguments. The agent calls it, and the result goes back to the model.

Over HTTP, the [specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) also says how an agent signs in. The server answers its first request with 401 and the address of a small JSON document. That document names the identity provider. The agent opens the login page in the browser, the user signs in, and the agent gets a token for this one server. The user never copies a key anywhere.

Our help desk has three tickets of two customers, and three users:

| User | Customer | Role |
|---|---|---|
| Emma | Contoso | Agent |
| Lucas | Contoso | Support lead |
| Anna | Northwind | Agent |

## The Version Everyone Writes First

The [official C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) makes the first version short. A class with two tools, and one key for every agent:

```csharp
builder.Services
    .AddMcpServer()
    .WithHttpTransport()
    .WithTools<TicketTools>();

var app = builder.Build();

app.Use(async (context, next) =>
{
    if (context.Request.Path.StartsWithSegments("/mcp") &&
        context.Request.Headers["X-Api-Key"] != app.Configuration["McpApiKey"])
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return;
    }

    await next();
});

app.MapMcp("/mcp");
app.Run();

[McpServerToolType]
public class TicketTools(TicketStore store)
{
    [McpServerTool, Description("Lists open help desk tickets.")]
    public IEnumerable<Ticket> GetOpenTickets() => store.Tickets.Where(t => t.IsOpen);

    [McpServerTool, Description("Closes a ticket.")]
    public string CloseTicket(int id)
    {
        store.Tickets.Single(t => t.Id == id).IsOpen = false;
        return $"Ticket {id} closed.";
    }
}
```

We called it with the SDK's own client, as an agent does:

![With the shared key, the agent lists the tickets of both customers and closes one of Contoso's](/Images/Blog/mcp-02-first-version.png)

It works, and that is the problem. Whoever has the key sees the tickets of every customer and can close any of them. The key says nothing about who is asking, so the audit log can not either. When one developer leaves, every agent needs a new key.

## Sign In as the User

The fix is not in the tools. It is in who calls them. The agent should come with a token that was issued to one user, for this one endpoint. The SDK has the two parts for this: `AddMcp()` answers the 401 with the address of the document the agent needs, and `AddAuthorizationFilters()` applies `[Authorize]` attributes to tools.

```csharp
TokenValidationParameters ValidationFor(string audience) => new()
{
    ValidIssuer = issuer,
    ValidAudience = audience,
    IssuerSigningKey = signingKey,
    NameClaimType = "name",
    RoleClaimType = "role"
};

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(JwtBearerDefaults.AuthenticationScheme, o => // the web API
    {
        o.TokenValidationParameters = ValidationFor("helpdesk-api");
        o.MapInboundClaims = false;
    })
    .AddJwtBearer("Mcp", o => // the MCP endpoint
    {
        o.TokenValidationParameters = ValidationFor(mcpUrl);
        o.MapInboundClaims = false;
        o.ForwardChallenge = McpAuthenticationDefaults.AuthenticationScheme;
    })
    .AddMcp(o => o.ResourceMetadata = new()
    {
        Resource = mcpUrl,
        AuthorizationServers = { issuer },
        ScopesSupported = ["tickets"]
    });

builder.Services.AddHttpContextAccessor();
builder.Services
    .AddMcpServer()
    .WithHttpTransport()
    .AddAuthorizationFilters()
    .WithTools<TicketTools>();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

app.MapMcp("/mcp").RequireAuthorization(p => p
    .AddAuthenticationSchemes("Mcp")
    .RequireAuthenticatedUser());
```

The tools now read the customer from the token, never from an argument the model could change:

```csharp
[McpServerToolType]
public class TicketTools(TicketStore store, IHttpContextAccessor http)
{
    private ClaimsPrincipal User => http.HttpContext!.User;

    [McpServerTool, Description("Lists the open help desk tickets of your company.")]
    public IEnumerable<Ticket> GetOpenTickets() =>
        store.Tickets.Where(t => t.IsOpen && t.Customer == User.FindFirstValue("customer"));

    [McpServerTool, Description("Closes a ticket of your company.")]
    [Authorize(Roles = "SupportLead")]
    public string CloseTicket(int id)
    {
        var ticket = store.Tickets.SingleOrDefault(t => t.Id == id && t.Customer == User.FindFirstValue("customer"))
            ?? throw new McpException($"There is no ticket {id} at your company.");

        ticket.IsOpen = false;
        return $"Ticket {id} closed by {User.Identity!.Name}.";
    }
}
```

We signed test tokens for the three users with a development key, standing in for an identity provider. Without a token, the endpoint answered as the specification asks:

```
401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="http://localhost:5302/.well-known/oauth-protected-resource/mcp"
```

With a token, each user got a different server:

![Emma sees one tool and the two tickets of Contoso, Lucas sees two tools and can close a ticket of Contoso but not of Northwind, Anna sees only the ticket of Northwind](/Images/Blog/mcp-03-per-user.png)

| User | Tools listed | Open tickets | Closes ticket 2 (Contoso) | Closes ticket 1 (Northwind) |
|---|---|---|---|---|
| Emma | 1 | 2 of Contoso | Refused: "Access forbidden: This tool requires authorization." | |
| Lucas | 2 | 2 of Contoso | Closed | Refused: "There is no ticket 1 at your company." |
| Anna | 1 | 1 of Northwind | | |

Emma's agent does not even learn that a tool for closing tickets exists. That matters more than it seems: a model can not misuse a tool it never saw.

Four details cost us the most time:

- **Turn off the mapping of claim names.** Our first run refused Lucas too. The JWT handler renames `role` to a long Microsoft claim type by default, so `[Authorize(Roles = "SupportLead")]` found no role at all. `MapInboundClaims = false` keeps the names of the token.
- **Give the MCP endpoint its own audience.** We sent Emma's MCP token to the web API of the same application. With the audience checked, it got 401. With the audience not checked, it got 200 and the tickets. An agent's token should open the MCP endpoint and nothing else.
- **Throw an `McpException` when the model should know why.** The SDK hides the message of other exceptions. Our first version threw an `InvalidOperationException`, and the agent only saw "An error occurred invoking 'close_ticket'." With an `McpException`, it saw the reason and could tell the user.
- **Tool names are changed to snake case.** `GetOpenTickets` is listed as `get_open_tickets`. Our first test called it by its C# name and got "Unknown tool".

## What Is Still Missing

The tokens in our test came from a key on the same machine. A real deployment needs more:

- **An identity provider for agents.** A login page, a consent page, PKCE, refresh tokens, and a client registration for Claude Code and Visual Studio Code, whose redirect addresses are on `localhost`.
- **Your real permissions and tenants.** A role in a token is not the permission system of your application. The checks should be the ones your web API uses, run again on every call.
- **Tools for the services you already have.** Every tool above is written by hand. An application with a hundred read methods needs a way to offer them without writing a hundred more.
- **A decision about changes.** The in-app assistant can ask "Close ticket 2?" and wait for a click. Your server can not ask anything through someone else's agent.
- **The rest:** results that must not contain secrets, an audit log entry for every call, and a way to cut an agent off.

## The Same Help Desk in ASP.NET Zero

ASP.NET Zero 16.1 has an MCP endpoint for its application services. It is off by default. It needs the built-in OpenIddict server, which issues the tokens, so both are turned on in the `appsettings.json` file of the `*.Web.Host` project:

```json
"OpenIddict": {
  "IsEnabled": "true"
},
"Mcp": {
  "IsEnabled": "true",
  "Path": "/mcp",
  "ResourceUrl": ""
}
```

If MCP is on and OpenIddict is not, the application does not start.

**Who may connect an agent.** A user needs the **Connecting AI agents** permission. The static admin roles have it. The permission is checked on every request. When it is removed, or the user or the tenant is deactivated, the next call of that user's agent is refused.

**Connecting.** The template contains an OpenIddict client named `ai-agent` for agents on the user's computer: no secret, PKCE required, and the `localhost` redirect addresses of Claude Code and Visual Studio Code. For Claude Code, one command:

```bash
claude mcp add --transport http --client-id ai-agent my-app https://localhost:44301/mcp
```

Then the agent opens the login page in the browser. The user enters the tenancy name, signs in and accepts the request on a consent page. The agent keeps a refresh token and renews its access token in the background.

![An agent signs in through the login and consent pages of the application and gets a token that only the MCP endpoint accepts](/Images/Blog/mcp-04-sign-in-flow.png)

**Which tools.** Every method of an application service becomes a tool if it reads data and requires authentication with `[AbpAuthorize]`. A method reads data if it is a `GET`, or if its name starts with `Get`. The name of the tool is `{Service}_{Method}`, for example `User_GetUsers` or `AuditLog_GetAuditLogs`. A help desk service of your own, `TicketAppService` with a `GetTickets` method, becomes `Ticket_GetTickets` without one line of MCP code.

Each user's list contains only the tools whose permissions and features that user has. The checks run again on every call, because a list can be old.

ASP.NET Zero leaves out what an agent should not get: the services of settings, API keys, sessions, single sign-on connections, passkeys and payments, and methods that only serve the user interface, such as Excel exports and lookup lists. You exclude a service or method of your own with one attribute:

```csharp
[DisableAgentTool]
public class SalaryAppService : AbpZeroTemplateAppServiceBase, ISalaryAppService
{
    // ...
}
```

A test in the template fails when a tool returns a text property with a name such as `Password`, `Secret`, `Token`, `ApiKey`, `ConnectionString` or `Credential`. Run it after you add a service.

**Only reading, by default.** Over MCP, ASP.NET Zero does not offer a method that changes data unless you allow it. A method with the `[AgentTool]` attribute can be used by the [in-app AI assistant](https://aspnetzero.com/blog/ai-assistant-with-user-permissions-in-dotnet), which asks the user before it calls it. Your application can not ask anyone through an external agent, so the endpoint leaves the method out, and Lucas closes the ticket in the application.

If you accept a change without this approval, allow it for that one method:

```csharp
[AgentTool(Description = "Closes a ticket.", AllowOverMcp = true)]
```

The permission of the user is still checked. A test in the template fails for each method that you allow, until you add it to the test as an exception. So nobody opens one by accident.

**The rest of the rules:**

- An MCP token works only at the MCP endpoint. The web API refuses it, and the MCP endpoint refuses cookies, API keys and the tokens of the user interface.
- The tenant is read from the token. The tenant headers of a request are ignored.
- Every call is saved in the audit log, with the tool and the client in its custom data, for example `MCP: User_GetUsers (client: ai-agent)`.
- An error comes back as text the model can read: a missing permission, a validation message or the text of a `UserFriendlyException`. Never a stack trace.
- MVC filters do not run for a tool call, so the HTML sanitizer of ASP.NET Zero runs as an argument processor instead.
- The application warns at startup when there are more than 150 tools. Agents choose worse from long lists.

## What It Does Not Do

- **No changes over MCP by default.** Agents can read. Creating, changing and deleting stay in the application and in the in-app assistant, except for the methods that you allow with `AllowOverMcp`.
- **No list of connected agents.** There is no page where a user or an administrator sees or revokes agents. To stop the agents of a user at once, remove the permission or deactivate the user.
- **A password change is not immediate.** The agent's access token works until it expires. Only its renewal is refused, after which the agent must sign in again.
- **No two-factor authentication on this login page.** The login page of the `*.Web.Host` project does not support it, and it does not let a user change an expired password. Such a user can not connect an agent.
- **Only tools.** No MCP resources or prompts.
- **No protection against text in your data.** The model decides which tool to call, and the text of a ticket can influence that decision. As long as you allow no changes, reading is the limit of the damage. Remember this before you set `AllowOverMcp`.

## When Something Else Is the Better Choice

- **Your users want answers inside your application:** an [in-app assistant](https://aspnetzero.com/blog/ai-assistant-with-user-permissions-in-dotnet). You choose the model, and it can ask before it changes something.
- **Another system needs your data, without a person:** an API key and your web API. MCP is for agents that work for a person.
- **Only your own developers need it, on a test database:** a local MCP server with a connection string is enough. Never with production data.

Whichever you choose, write one test that signs in as a user without permissions and checks the tool list. If it is not empty, a model will find what is in it.

## Learn More

- [MCP Integration](https://docs.aspnetzero.com/aspnet-core-angular/latest/Infrastructure-Core-Angular-MCP-Integration): Enabling the endpoint, connecting agents and selecting tools in ASP.NET Zero.
- [MCP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization): How agents find the identity provider and sign in.
- [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk): The SDK used in the first half of this post.
- [Add an AI Assistant to Your .NET App, With Permissions](https://aspnetzero.com/blog/ai-assistant-with-user-permissions-in-dotnet): The assistant inside the application.
