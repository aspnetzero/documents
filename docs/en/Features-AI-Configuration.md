# Setting Up the AI Features

This document explains how to connect an AI service, turn on the assistant and give it to your users. See [AI Features](Features-AI.md) for an overview.

## Quick Start

You need an API key of one of the supported services. To try it without a key, see [Ollama](#ollama).

1. Save the API key as a user secret of the `*.Web.Host` or `*.Web.Mvc` project. Run this command in the folder of the project:

   ```bash
   dotnet user-secrets set "Ai:Services:anthropic:ApiKey" "your-api-key"
   ```

2. Start the application and log in as a host administrator.
3. Go to **Administration > Settings > AI** and select **Enable the AI assistant**.
4. Click **Add a model** and select a model of your service.
5. Click **Save all** and refresh the page. The **AI assistant** menu appears.
6. Open it and ask "Which editions do we have?".
7. To give the assistant to other users, open **Administration > Roles**, edit a role and select the **AI > AI assistant** permission.

If you do not get an answer, see [Troubleshooting](#troubleshooting).

## AI Services

The services are defined in the `Ai:Services` section of the **appsettings.json** file of the `*.Web.Host` or `*.Web.Mvc` project. All supported services are already there, with empty API keys:

```json
"Ai": {
    "Services": {
        "openai": {
            "DisplayName": "OpenAI",
            "Provider": "openai",
            "ApiKey": "",
            "Endpoint": "",
            "TimeoutInSeconds": 60,
            "Models": [
                "gpt-6.2-sol",
                "gpt-6.3-astra",
                "gpt-6-luna"
            ],
            "EmbeddingModels": [
                "text-embedding-3-small",
                "text-embedding-3-large"
            ]
        },
        ...
    }
}
```

| Setting | Description |
|---|---|
| `DisplayName` | The name that is shown in the application. |
| `Provider` | One of `openai`, `azure-openai`, `openai-compatible`, `anthropic`, `gemini` and `ollama`. If it is empty, the name of the service is used. |
| `ApiKey` | The API key of the service. Ollama does not need one. |
| `Endpoint` | The address of the service. It is required for `azure-openai`, `openai-compatible` and `ollama`. |
| `TimeoutInSeconds` | The longest time to wait for an answer, or between two parts of an answer. It can be between 1 and 300. |
| `Models` | The models that can be selected in the application. |
| `EmbeddingModels` | The models that can be used for [AI documents](Features-AI-Documents.md). |

Only the services that have an API key, or an endpoint if the service does not need a key, can be selected in the settings.

> AI services retire their models regularly. Check the model list of your service, and update `Models` before a model is turned off.

### Saving the API Key

Do not write an API key to **appsettings.json**, because this file is in source control.

* **On a developer computer**, use a user secret as in the quick start.
* **On a server**, use an environment variable. Write two underscores instead of a colon: `Ai__Services__openai__ApiKey`.

Restart the application after you change the configuration.

### OpenAI, Anthropic and Google Gemini

These services only need an `ApiKey`. Anthropic does not have embedding models, so add a second service if you want to use AI documents with it.

### Azure OpenAI

`Endpoint` is the address of your resource. `Models` contains the names of your **deployments**, not the names of the models:

```json
"azure-openai": {
    "DisplayName": "Azure OpenAI",
    "Provider": "azure-openai",
    "ApiKey": "",
    "Endpoint": "https://my-resource.openai.azure.com",
    "TimeoutInSeconds": 60,
    "Models": [ "my-chat-deployment" ],
    "EmbeddingModels": [ "my-embedding-deployment" ]
}
```

### Ollama

[Ollama](https://ollama.com) runs open models on your own computer or server. It does not need an API key, and your data stays in your network.

1. Install Ollama and download a model that supports tools, for example `ollama pull qwen3:4b`.
2. Enter the address and the models:

```json
"ollama": {
    "DisplayName": "Ollama",
    "Provider": "ollama",
    "ApiKey": "",
    "Endpoint": "http://localhost:11434",
    "TimeoutInSeconds": 120,
    "Models": [ "qwen3:4b" ],
    "EmbeddingModels": [ "qwen3-embedding:4b" ]
}
```

Small models make more mistakes with tools than the models of the large services. A model also starts slowly when it is used for the first time, so give it a longer timeout.

### Other Services

Many services and gateways have an API that is compatible with OpenAI. Add them with a new name. You can also add more than one service of the same provider in this way:

```json
"my-gateway": {
    "DisplayName": "Company gateway",
    "Provider": "openai-compatible",
    "ApiKey": "",
    "Endpoint": "https://ai.example.com/v1",
    "TimeoutInSeconds": 60,
    "Models": [ "company-model" ],
    "EmbeddingModels": []
}
```

## Settings

Log in as a host administrator and go to **Administration > Settings > AI**. These settings are for all tenants.

<img src="images/features-ai-settings.png" alt="AI settings" class="img-thumbnail" />

| Setting | Description |
|---|---|
| **Enable the AI assistant** | Shows the **AI assistant** page to the users who have its permission. |
| **AI models of the assistant** | The first model answers. The others are backups, in this order. If the list is empty, the first configured service is used. |
| **Embedding model of the AI documents** | Turns on [AI documents](Features-AI-Documents.md). The model is tested with a real call before it is saved. |
| **Delete AI conversations after (days)** | Deletes old conversations automatically. `0` keeps them until the user deletes them. |
| **Limits of the host** | Limits for host users. The [limits of a tenant](Features-AI-Usage-And-Limits.md) come from its features. |

### When Is the Next Model Used?

A request that fails because of a rate limit, a server error or a lost connection is first sent again to the same service, two times by default. If the service asks to wait longer than 10 seconds, the request is not sent again. If the service still fails, or the wait is too long, the next model is used:

| Problem of the first model | What happens |
|---|---|
| Its service has a rate limit, is not available, does not answer in time or has no credit left | The next model answers. The user does not see a difference. |
| Its service failed very often in the last seconds | The service is not called for a short time, and the next model answers at once. |
| `Endpoint` is not a valid address, or it can not be reached | The next model answers here too, so the user does not see the problem. It is only written to the logs. |
| The API key or a required `Endpoint` is missing | The model is left out and the next model answers. This is not written to the logs. |
| The API key or the name of the model is wrong | The user sees an error, and the details are written to the logs. This must be corrected, so it is not hidden by the next model. |
| The connection is lost after the first words of the answer | The user sees an error and can click **Try again**. |

Select a backup model of **another** service. A model of the same service usually has the same problem at the same time.

If you have only one model, the user sees an error instead. To change the number of the retries or the longest wait (`MaxRetryDelay`), see [Retry and Circuit Breaker](https://docs.aspnetzero.com/aspnetboilerplate/latest/AI#retry-and-circuit-breaker) in the documents of the framework.

After you change the services, check **By model** on the [AI usage](Features-AI-Usage-And-Limits.md#usage-report) page. If only the backup model is used, check the API key and `Endpoint` of the first model, and look for the reason in the logs.

## Permissions

| Permission | Allows |
|---|---|
| **AI > AI assistant** | Using the assistant. |
| **Administration > AI documents** | Seeing the documents of the assistant. |
| **AI documents > Adding AI documents** | Uploading documents and indexing them again. |
| **AI documents > Deleting AI documents** | Deleting documents. |
| **Administration > AI usage** | Seeing the usage report. |

The static **Admin** roles have these permissions by default. Give them to your other roles in **Administration > Roles**:

<img src="images/features-ai-role-permission.png" alt="AI permissions of a role" class="img-thumbnail" />

The **AI > AI assistant** permission only opens the page. What the assistant can read or change depends on the other permissions of the user. See [What the Assistant Can Do](Features-AI-Assistant.md#what-the-assistant-can-do).

A tenant has these permissions only if its edition has the **AI assistant** feature. It is turned on by default. See [Turning AI Off for an Edition](Features-AI-Usage-And-Limits.md#turning-ai-off-for-an-edition).

## What Is Sent to the AI Service

* The messages of the user and the previous messages of the conversation
* The results of the tools that the assistant uses, for example a list of users
* The parts of the documents that match a question, and the text of every document when it is indexed

The assistant can only read the data that the user is allowed to see. Prompts and answers are not written to the audit logs.

Check the data processing terms of the AI service before you enable the assistant. If the data must stay in your network, use Ollama or another service that runs there.

## Troubleshooting

The user sees a short message. The full answer of the AI service is in the logs, in **Administration > Maintenance > Website Logs**.

| Problem | Reason |
|---|---|
| "No AI service is ready" in the settings | No service has an API key, or the application is not restarted after the change. |
| The **AI assistant** menu is missing | The assistant is not enabled in the host settings, the edition of the tenant does not have the [**AI assistant** feature](Features-AI-Usage-And-Limits.md#turning-ai-off-for-an-edition), or the user does not have the permission. Refresh the page after a change. |
| An AI permission is missing when you edit a role of a tenant | The edition of the tenant does not have the **AI assistant** feature. |
| "The AI service is not configured correctly" | The API key is missing or wrong, `Endpoint` is not a valid address, or the account has no credit left. |
| "The AI service did not accept the message" | The service does not know the name of the model. For Azure OpenAI, this is the name of the **deployment**. If the name is correct, the conversation is too long for the model, or the service refused the content. |
| "The AI service is not available" | The service has a problem, or `Endpoint` can not be reached. Check the address and the firewall. |
| "The AI service is busy" | The service has a rate limit. Add a model of a second service. |
| "The AI service did not answer in time" | Increase `TimeoutInSeconds`, or select a faster model. |
| "The embedding model can not be used" | See the [requirements](Features-AI-Documents.md#requirements) of AI documents. |

## Next

* [AI Assistant](Features-AI-Assistant.md)
