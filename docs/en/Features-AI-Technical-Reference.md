# AI Technical Reference

This document lists what the [AI features](Features-AI.md) add to an ASP.NET Zero solution: packages, classes, tables, permissions, settings and UI files. Use it to find the right place for a change, and to upgrade an existing project.

To learn how to write a tool or an agent, see [Developing AI Agents](Features-AI-Developing-Agents.md).

## Packages

| Package | Project | Used for |
|---|---|---|
| `Abp.AI.OpenAI` | `*.Core` | OpenAI, Azure OpenAI and services with an OpenAI compatible API |
| `Abp.AI.Anthropic`, `Abp.AI.Gemini`, `Abp.AI.Ollama` | `*.Core` | The other AI services. Each package brings the client library of its service. |
| `PdfPig`, `DocumentFormat.OpenXml` | `*.Core` | Reading .pdf and .docx files |
| `Abp.AspNetCore.AgentTools` | `*.Web.Core` | Using application services as tools |
| `Abp.AspNetCore.AI` | `*.Web.Core` | Streaming an answer to the browser |
| `markdown-it` (npm) | Angular, React and MVC | Showing the Markdown of an answer |

If you never use one of the AI services, you can remove its package from the `*.Core` project and its module (for example `AbpAiGeminiModule`) from the `DependsOn` attribute of the core module. Also remove the service from **appsettings.json**.

## Backend

### Where to Find the Code

| Folder | Content |
|---|---|
| `*.Core.Shared/Ai` | Constants, such as the size of a document and the length of a message |
| `*.Core/Ai` | Reading the services from the configuration, the selected models, error texts |
| `*.Core/Ai/Conversations` | Saving, reading and deleting conversations, approvals |
| `*.Core/Ai/Knowledge` | Uploading, reading, indexing and searching documents |
| `*.Core/Ai/Usage` | Counting tokens, limits and the figures of the report |
| `*.Application.Shared/Ai` | Interfaces of the application services and their DTOs |
| `*.Application/Ai` | `AiAssistantAgent`, `AiToolApprovalDescriber` and the application services |
| `*.EntityFrameworkCore/EntityFrameworkCore/Ai` | The embedding table and the vector search in SQL Server |
| `*.Web.Core/AgentTools` | Selects the application services that can be tools |
| `*.Web.Core/Controllers` | `AiChatControllerBase` and `AiDocumentsControllerBase` |

### Main Classes

| Class | What it does |
|---|---|
| `AiAssistantAgent` | The assistant: its instructions and tools. This is the class that you change most often. |
| `AiToolApprovalDescriber` | Creates the texts of the approval card. |
| `AiServiceCatalog` | Reads the `Ai:Services` section. |
| `AiDefaultModelManager` | Reads and saves the models that are selected in the settings. |
| `AiErrorTextProvider` | Turns an error of an AI service into a text for the user. |
| `AiConversationManager` | Starts, renames and deletes conversations, and checks that they belong to the user. |
| `AiConversationStore` | Saves the messages for the agent (`IAiConversationStore` of ABP). |
| `AiDocumentManager` | Uploads and deletes documents and starts the indexing. |
| `AiDocumentIndexer` | Reads a file, divides its text and gets the embeddings. |
| `AiKnowledgeSearcher` | Searches the documents of the current tenant. |
| `AiUsageTracker` | Checks the limits before a call and saves the used tokens after it (`IAiUsageTracker` of ABP). |
| `AiUsageLimitProvider` | Reads the limits from the features or, for the host, from the settings. |
| `AiUsageReader` | Returns the figures of the usage report. |

### Application Services

| Service | Methods |
|---|---|
| `IAiConversationAppService` | `GetConversations`, `GetConversation`, `RenameConversation`, `DeleteConversation` |
| `IAiDocumentAppService` | `GetDocuments`, `GetKnowledgeBaseInfo`, `IndexDocument`, `IndexUnsearchableDocuments`, `DeleteDocument` |
| `IAiUsageAppService` | `GetReport` |

The AI settings are a part of `IHostSettingsAppService` (`HostAiSettingsEditDto`).

### Other Endpoints

| Address | Used for |
|---|---|
| `POST /AiChat/Stream` | Sends a message or the decision about a change, and streams the answer |
| `POST /AiDocuments/Upload` | Uploads a document |

In the MVC project, the addresses start with `/App`. A user can get two answers at the same time. This is the `MaxConcurrentAnswersPerUser` constant in `AiConversationConsts`.

### Background Work

| Class | When | What it does |
|---|---|---|
| `IndexAiDocumentJob` | After an upload, or after **Index again** | Indexes a document. If two applications run on the same database, only one of them indexes it. |
| `AiConversationRetentionWorker` | Every hour | Deletes the conversations that are older than the setting. |
| `AiUsageMaintenanceWorker` | Every 30 minutes | Completes the records of calls that did not end within an hour, for example because the application stopped. Deletes counters that are older than 90 days. |

## Database

| Table | Content | Database |
|---|---|---|
| `AppAiConversations` | Title, owner and last message time of a conversation | Tenant |
| `AppAiConversationMessages` | The messages, with the tool calls and their results | Tenant |
| `AppAiDocuments` | Name, size, status and embedding model of a document. The file itself is a binary object. | Tenant |
| `AppAiDocumentChunks` | The text parts of a document | Tenant |
| `AppAiDocumentChunkEmbeddings` | The embedding of each part, `vector(1536)` | Tenant |
| `AppAiUsageRecords` | One record for each call to a model | Host |
| `AppAiUsageCounters` | The used and reserved amounts of the limits | Host |

"Tenant" means the database of the tenant, if it has its own one. Otherwise, it is the host database.

The tables are created by the migrations `Added_AiUsage`, `Added_AiConversations` and `Added_AiDocuments`. `AppAiDocumentChunkEmbeddings` is created only if the database supports the `vector` type. On an older SQL Server, the migration completes without this table.

The `Added_AuditLog_TraceId_And_AiUsage_Details` migration adds these columns:

| Table | Column | Content |
|---|---|---|
| `AbpAuditLogs` | `TraceId` | The trace id of the request. It is a column of ABP for all audit logs, not only for AI. |
| `AppAiUsageRecords` | `ProviderName` | The provider of the service that answered, for example `anthropic` |
| `AppAiUsageRecords` | `CacheCreationInputTokens` | The input tokens that were written to the prompt cache. `CachedInputTokens` contains the ones that were read from it. |
| `AppAiUsageRecords` | `ConversationId` | The conversation of the assistant, or empty |
| `AppAiUsageRecords` | `TraceId` | The trace id of the request, or empty |

> `AppAiDocumentChunkEmbeddings` is in the EF Core model only for SQL Server. If you use another database, AI documents are not available until you implement [`IAiEmbeddingStore`](Features-AI-Documents.md#using-another-vector-database).

## Permissions, Features and Settings

### Permissions

| Name | Text |
|---|---|
| `Pages.Ai` | **AI** |
| `Pages.Ai.Assistant` | **AI assistant** |
| `Pages.Administration.AiDocuments` | **AI documents** |
| `Pages.Administration.AiDocuments.Create` | **Adding AI documents** |
| `Pages.Administration.AiDocuments.Delete` | **Deleting AI documents** |
| `Pages.Administration.AiUsage` | **AI usage** |

All of them depend on the `App.Ai` feature (`AiFeatureDependency` in `AppAuthorizationProvider`). A tenant without the feature does not have them. Give the same dependency to a new permission of an AI page.

### Features

| Name | Default |
|---|---|
| `App.Ai` | `true` |
| `App.Ai.MonthlyTokenLimit` | `0` (unlimited) |
| `App.Ai.DailyRequestLimitPerUser` | `0` (unlimited) |
| `App.Ai.MaxKnowledgeDocumentCount` | `0` (unlimited) |

The three limits are children of `App.Ai`. See [Turning AI Off for an Edition](Features-AI-Usage-And-Limits.md#turning-ai-off-for-an-edition).

### Settings

All of them are application settings. Change them in **Administration > Settings > AI** of the host.

| Name | Default | Description |
|---|---|---|
| `App.Ai.IsEnabled` | `false` | Shows the assistant page |
| `App.Ai.DefaultModels` | empty | The models of the assistant, in order |
| `App.Ai.EmbeddingModel` | empty | The embedding model. AI documents are turned off if it is empty. |
| `App.Ai.ConversationRetentionInDays` | `0` | Deletes old conversations. `0` keeps them. |
| `App.Ai.MonthlyTokenLimit` | `0` | Token limit of the host |
| `App.Ai.DailyRequestLimitPerUser` | `0` | Request limit of each host user |

The AI services and their API keys are not settings. They are in the [configuration](Features-AI-Configuration.md#ai-services) of the application.

## User Interface

| Page | Angular (`src/app`) | React (`src/pages/admin`) | MVC (`Areas/App/Views`) |
|---|---|---|---|
| AI assistant | `main/ai-assistant` | `ai-assistant` | `AiAssistant` |
| AI documents | `admin/ai-documents` | `ai-documents` | `AiDocuments` |
| AI usage | `admin/ai-usage` | `ai-usage` | `AiUsage` |
| AI tab of the settings | `admin/settings/host-ai-settings.component.ts` | `settings/host/components/AiSettingsTab.tsx` | `HostSettings` |

The scripts of the MVC pages are in the `wwwroot/view-resources/Areas/App/Views` folder.

| Page | Address in Angular | Address in React | Address in MVC |
|---|---|---|---|
| AI assistant | `/app/main/ai-assistant` | `/app/ai-assistant` | `/App/AiAssistant` |
| AI documents | `/app/admin/ai-documents` | `/app/admin/ai-documents` | `/App/AiDocuments` |
| AI usage | `/app/admin/ai-usage` | `/app/admin/ai-usage` | `/App/AiUsage` |

## Extension Points

| You want | Change or replace |
|---|---|
| Another tool or other instructions | [`AiAssistantAgent`](Features-AI-Developing-Agents.md#adding-an-application-service-to-the-assistant) |
| Names instead of ids on the approval card | [`AiToolApprovalDescriber`](Features-AI-Developing-Agents.md#showing-names-instead-of-ids) |
| Another file type for AI documents | [`IAiDocumentTextReader`](Features-AI-Documents.md#supporting-another-file-type) |
| Another vector database | [`IAiEmbeddingStore`](Features-AI-Documents.md#using-another-vector-database) |
| Another way to calculate the limits | [`IAiUsageLimitProvider`](Features-AI-Usage-And-Limits.md#for-developers) |
| Other error texts | `IAiErrorTextProvider`, or the texts in the localization files |
| Services that are not in the configuration, for example in a table | `IAiServiceCatalog` |
| Change or check everything that is sent to a model, for example to hide personal data | A [middleware](Features-AI-Developing-Agents.md#middleware) |
| Traces and metrics of the agents | The `Abp.AI` source of [OpenTelemetry](Features-AI-Developing-Agents.md#traces) |
| Other retry or circuit breaker values | `Configuration.Modules.AbpAi().Resilience`, see [Retry and Circuit Breaker](https://docs.aspnetzero.com/aspnetboilerplate/latest/AI#retry-and-circuit-breaker) |

## Privacy

* A user can only see their own conversations. There is no page for administrators to read them.
* The conversations of a user are a part of the collected data that the user can download (`AiConversations.json`).
* When a user is deleted, their conversations are deleted too.
* Usage records contain the tokens, the model, the user and the id of the conversation, but not the text of a message.
* Prompts and answers are not written to the audit logs. The calls of application services are, for example `Assistant: User_GetUsers (conversation: 0b0e7a52-6c1d-4f0e-9a43-2f6a8f1d2c11)`. The calls of tool classes, such as the search in the AI documents, are not.
* Prompts and answers are not written to the traces of the agents.

## Upgrading an Existing Project

1. Merge the changes and run the `*.Migrator` project. Do this before you start the application: ABP writes the trace id to every audit log, so audit logs can not be saved without the new `TraceId` column.
2. Copy the new services in the `Ai:Services` section to your own **appsettings.json** files, and keep your API keys.
3. Replace the old OpenAI models. OpenAI turned off `gpt-4.1-nano` on 23 October 2026, and `gpt-5` and `gpt-5-mini` on 11 December 2026. It turns off the other models of the `gpt-4.1` and `gpt-4o` families on 14 January 2027.
4. Install the npm packages, because `markdown-it` is new.
5. Give the new permissions to your roles. Only the static **Admin** roles get them automatically.
6. Check your editions. The `App.Ai` feature is turned on for all of them and its limits are unlimited, so the pricing table shows AI even before you turn on the assistant. Set the limits, turn off the feature or hide the rows. See [On the Pricing Table](Features-AI-Usage-And-Limits.md#on-the-pricing-table).
7. Turn on the assistant in **Administration > Settings > AI**. It is turned off by default.

### Changes That Can Affect Your Code

* `IAiChatClientFactory`, `IAiHttpClientFactory`, `IAiSamplingRejections` and `AiProviderCapabilities` are removed from the `*.Core` project. `Abp.AI` has interfaces with the names `IAiChatClientFactory` and `IAiHttpClientFactory`, but their members are different.
* `IAiChatService` and the existing keys of the `Ai:Services` section still work.
* The AI calls of [workflows](Features-Workflows.md) use the new infrastructure. They are counted for the monthly token limit of the tenant, and they are in the usage report. The own limits of the workflows did not change.
* The Docker files in `docker/preview` use SQL Server 2025.

## What Is Not Included

* Creating images, and converting speech to text or text to speech
* The assistant page in the mobile application
* API keys per tenant. All tenants use the services of the host.
* Permissions for a single AI document. Every user of the assistant gets answers from all documents of the tenant.
* Prices. The usage report shows tokens, not money. The usage records contain what you need to calculate the price yourself.
