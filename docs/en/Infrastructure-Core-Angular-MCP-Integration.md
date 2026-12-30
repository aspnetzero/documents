# MCP Integration

[MCP](https://modelcontextprotocol.io) (Model Context Protocol) is the protocol that AI agents, such as Claude Code and Visual Studio Code, use to call external tools. ASP.NET Zero has an MCP endpoint that lets these agents call your application services. An agent works for a user: it signs in with the account of that user and can only do what that user is allowed to do.

* The endpoint is turned off by default.
* Only methods that read data are available to agents. You enable other methods one by one.
* Permission, feature, tenant, validation and audit logging rules are applied to every call.
* An agent needs an access token that is issued for a user. Cookies, API keys and the tokens of the user interface are not accepted.

## Enabling the Endpoint

The endpoint uses [OpenIddict](Infrastructure-Core-Angular-OpenIddict-Integration.md) to sign users in. Enable both of them in the **appsettings.json** file of the `*.Web.Host` project:

```json
"OpenIddict": {
    "IsEnabled": "true",
    ...
},
"Mcp": {
    "IsEnabled": "true",
    "Path": "/mcp",
    "ResourceUrl": ""
}
```

* **IsEnabled**: Indicates if the MCP endpoint is enabled or not. The application does not start if MCP is enabled and OpenIddict is not.
* **Path**: The path of the endpoint.
* **ResourceUrl**: The public URL of the endpoint. If it is empty, it is created from `App:ServerRootAddress` and `Path`. Agents must use exactly this URL.

When the application starts, the endpoint is available at `https://localhost:44301/mcp`.

> Before you go to production, replace the development certificates in the `OpenIddictRegistrar` class with your own certificates. See the [OpenIddict documentation](https://documentation.openiddict.com/configuration/encryption-and-signing-credentials).

## Selecting Who Can Connect an Agent

A user needs the **Connecting AI agents** permission (`Pages.ConnectAiAgents`). You can give it to a role on the **Administration > Roles** page. The static **Admin** roles have it by default.

The permission is checked on every request. If you remove it from a user, the agents of that user stop working immediately. The same happens when the user or the tenant is deactivated.

## Defining the Agent as a Client

Agents connect as an OpenIddict client. **appsettings.json** contains a client with the name `ai-agent`:

```json
{
    "ClientId": "ai-agent",
    "ClientSecret": "",
    "DisplayName": "AI Agent",
    "ApplicationType": "native",
    "ConsentType": "explicit",
    "RedirectUris": [
        "http://localhost/callback",
        "http://127.0.0.1/"
    ],
    "PostLogoutRedirectUris": [],
    "Scopes": [
        "mcp"
    ],
    "Permissions": [
        "ept:authorization",
        "ept:token",
        "ept:revocation",
        "gt:authorization_code",
        "gt:refresh_token",
        "rst:code"
    ],
    "Requirements": [
        "ft:pkce"
    ]
}
```

* An agent on the computer of a user can not keep a secret, so `ClientSecret` is empty and PKCE is required.
* `ApplicationType` is `native`, so an agent can use any port in a `localhost` or `127.0.0.1` redirect URL.
* `http://localhost/callback` is used by Claude Code, `http://127.0.0.1/` is used by Visual Studio Code. If you use another agent, find its redirect URL in its own documentation and add it to `RedirectUris`.

The client is saved to the database when the application starts with MCP enabled for the first time. Later changes in **appsettings.json** do not update a client that is already in the database. To change it, update the record in the `OpenIddictApplications` table, or delete the record and restart the application.

## Connecting an Agent

### Claude Code

Run this command, then open Claude Code and use its `/mcp` command to sign in:

```bash
claude mcp add --transport http --client-id ai-agent my-app https://localhost:44301/mcp
```

### Visual Studio Code

Add the server to the `.mcp.json` file in the root folder of your workspace:

```json
{
    "mcpServers": {
        "my-app": {
            "type": "http",
            "url": "https://localhost:44301/mcp",
            "oauthClientId": "ai-agent",
            "tools": ["*"]
        }
    }
}
```

See the [Visual Studio Code documentation](https://code.visualstudio.com/docs/copilot/reference/mcp-configuration) for other options.

### Signing In

The agent opens the login page of your application in the browser. Enter the tenancy name and sign in, then accept the request on the next page. The agent gets its token and lists the tools.

The agent renews its token in the background. The user is checked again every time, so an agent must sign in again after the user changes the password.

> The development certificate of ASP.NET Core must be trusted on your computer. Some agents run on Node.js and do not use the certificate store of the operating system. For these agents, set the `NODE_EXTRA_CA_CERTS` environment variable to the path of the exported certificate.

> The login page of the `*.Web.Host` project does not support two factor authentication and does not let a user change an expired password. A user who needs one of these can not connect an agent.

## Which Methods Are Available

An application service method is available to agents if all of these are true:

* It reads data: it is a `GET` method, or its name starts with `Get` and it has the `[HttpPost]` attribute. `IsReadOnly` of the `[AgentTool]` attribute changes this for a method. See [A Method That Looks Like It Reads Data](Features-AI-Developing-Agents.md#a-method-that-looks-like-it-reads-data).
* It requires authentication with `[AbpAuthorize]`. Anonymous methods are never available.
* It does not take or return files.
* It is not excluded with `[DisableAgentTool]`.

The name of a tool is `{Service}_{Method}`, for example `User_GetUsers`. An agent sees only the tools that its user has permission for.

ASP.NET Zero excludes services that return passwords, keys or tokens, such as the settings services, and methods that are only useful for the user interface, such as Excel exports and lookup lists.

### Enabling a Method

To let agents call a method that creates, updates or deletes data, add the `[AgentTool]` attribute to it and set `AllowOverMcp` to `true`:

```csharp
[AbpAuthorize(AppPermissions.Pages_Administration_Users_Unlock)]
[AgentTool(Description = "Unlocks a user who is locked out.", AllowOverMcp = true)]
public async Task UnlockUser(EntityDto<long> input)
{
    //...
}
```

Without `AllowOverMcp`, the method is not available over MCP. You can also use this attribute to change the `Name` or the `Description` of a tool. Agents select a tool by its description, so a good description gives better results.

The `Should_Not_Change_Data_Over_Mcp` test in the `AiAssistantAgentTools_Tests` class fails after this change, because it does not accept a method that changes data over MCP. Replace its check with a list of the methods that you enabled:

```csharp
_fixture.Tools
    .Where(tool => !tool.IsReadOnly && tool.IsAllowedOverMcp)
    .Select(tool => tool.Name)
    .ShouldBe(["User_UnlockUser"]);
```

> An agent decides by itself when it calls a tool, and text in your data can influence that decision. Enable only the methods whose effects you accept in this situation.

### Excluding a Service or a Method

Your own application services follow the same rules, so their `Get` methods become available when you enable MCP. Add the `[DisableAgentTool]` attribute to a service or a method to exclude it:

```csharp
[DisableAgentTool]
public class SalaryAppService : AbpZeroTemplateAppServiceBase, ISalaryAppService
{
    //...
}
```

> The result of a tool is sent to the provider of the AI model. Exclude every method that returns data that must not leave your system.

The `AgentToolCatalog_Tests` class in the test project fails if a tool returns a property with a name such as `Password`, `Secret` or `Token`. Run it after you add a new application service.

## Security

* A token of an agent works only at the MCP endpoint. Your web API refuses it.
* The tenant is read from the token. An agent can not change it with a header or a cookie.
* Every call is saved to the [audit logs](Features-Angular-Audit-Logs.md). The custom data of the record contains the name of the tool and the client, for example `MCP: User_GetUsers (client: ai-agent)`.
* You can limit the number of requests with a [rate limiting](Features-Rate-Limiting.md) policy. Use `/mcp` as the endpoint pattern.
* MVC filters do not run for a tool. If you add a custom action filter to your application, write an `IAgentToolArgumentProcessor` for it and add it to `agentTools.ArgumentProcessors` in the `AgentToolsConfigurer` class. ASP.NET Zero does this for the HTML sanitizer.

## Troubleshooting

| Problem | Reason |
|---------|--------|
| `/mcp` returns `404` | `Mcp:IsEnabled` is `false`. |
| `/mcp` returns `401` | The token is missing, expired, or not issued for the MCP endpoint. The agent must sign in again. |
| `/mcp` returns `403` | The user does not have the **Connecting AI agents** permission, or the user or the tenant is not active. |
| The browser shows an `invalid_request` error for the `redirect_uri` | The redirect URL of the agent is not in the `RedirectUris` of the client. |
| The browser shows an `invalid_scope` error | The agent did not request the `mcp` scope. |
| The browser shows an `invalid_target` error | The agent uses a URL that is different from `Mcp:ResourceUrl`. |
| A tool is missing | The user does not have its permission, or the method does not match the rules above. |

## More

See the [MCP document of ASP.NET Boilerplate](https://docs.aspnetzero.com/aspnetboilerplate/latest/MCP) for all options.
