# AI Features

ASP.NET Zero has a built-in AI assistant. Your users ask questions in their own language, and the assistant answers with the data of your application and with the documents that you upload. It can also make changes, but only after the user approves them.

The same features are available in the MVC, Angular and React UIs. The assistant is turned off until a host administrator turns it on.

<img src="images/features-ai-assistant.png" alt="AI assistant" class="img-thumbnail" />

## What Is Included

| Part | What it does |
|---|---|
| [AI assistant](Features-AI-Assistant.md) | A chat page. It answers questions about users, roles, organization units and more, and it can make a few changes after an approval. |
| [AI documents](Features-AI-Documents.md) | Upload guides, policies and contracts. The assistant finds the answer in them and shows which documents it read. |
| [Usage and limits](Features-AI-Usage-And-Limits.md) | Limit the usage per edition, tenant and user, and see who uses how many tokens. |
| [Many AI services](Features-AI-Configuration.md) | OpenAI, Azure OpenAI, Anthropic, Google Gemini, Ollama and every service with an OpenAI compatible API. If a service is not available, the next one answers. |
| [AI agents in code](Features-AI-Developing-Agents.md) | Let the assistant use your own application services, or write a new agent as a C# class. |

### For Users

* Ask a question instead of searching on several pages, for example "Which users are in the Finance unit?".
* Get answers from the documents of the company, with the names of the documents.
* Ask for a change, check what will be changed, and approve or reject it.

### For Administrators

* Select the models, and add a second one as a backup.
* Decide who can use the assistant with a permission. The assistant never gets more rights than the user.
* Sell or limit the AI usage with your editions. An edition can also be without AI.
* See the used tokens per day, model, feature, user and tenant.
* Find what the assistant changed in the audit logs, with the id of the conversation and the trace id.

### For Developers

* An application service becomes a tool of the assistant with one line of code. Its permission, validation and audit logging rules stay the same.
* An agent is a class with instructions, tools and, if you want, a typed answer.
* Failover, retries, prompt caching, limits and usage records work without extra code.
* A middleware can change or check everything that is sent to a model, and the calls are written as OpenTelemetry traces.
* Agents can be tested without a network connection.

## How It Works

<img src="images/features-ai-how-it-works.png" alt="How a question is answered" class="img-thumbnail" />

1. The user writes a question on the **AI assistant** page. The agent adds the tools that this user is allowed to use.
2. The limits of the tenant and the user are checked. This happens before every call to an AI service.
3. The first model of the settings gets the question. If its service is busy or not available, the next model gets it.
4. If the model needs data, it asks for a tool. The application runs the tool with the permissions of the user and sends the result to the model. This can be repeated a few times for one question.
5. If a tool changes data, the application stops and asks the user first.

The answer is shown while it is written. Then the conversation and the used tokens are saved.

The model never connects to your database. It only sees the results of the tools that the application runs.

## Where to Find It

| Menu | Used for | Permission |
|---|---|---|
| **AI assistant** | Asking questions | **AI > AI assistant** |
| **Administration > AI documents** | Uploading the documents | **Administration > AI documents** |
| **Administration > AI usage** | The usage report | **Administration > AI usage** |
| **Administration > Settings > AI** (host) | Turning on the assistant, selecting the models, limits of the host | **Settings** |
| **Saas > Editions** and **Saas > Tenants** (host) | Turning AI on or off for an edition or a tenant, and their limits | **Editing edition**, **Changing features** |

## Requirements

| Feature | Needs |
|---|---|
| AI assistant and your own agents | An API key of an AI service, or an Ollama server |
| AI documents | An embedding model, and **SQL Server 2025** or **Azure SQL** |
| Usage report and limits | Nothing else |

On an older SQL Server, only AI documents are not available. All other features work.

## Terms

| Term | Meaning |
|---|---|
| **Model** | The program that writes the answer, for example `claude-sonnet-5-6` or `gpt-6.2-sol`. It runs at an AI service or on your own server. |
| **Token** | A piece of a word. AI services count the text that you send (input) and the text that they write (output) in tokens. |
| **Tool** | A method of your application that the model can ask for, for example the list of users. |
| **Agent** | A class that sends the question, the instructions and the tools to a model. The AI assistant is an agent. |
| **Embedding** | A list of numbers that represents the meaning of a text. It is used to search in documents. |

## Documents

Start with the first document. The next three explain the pages, and the last two are for developers.

* [Setting Up the AI Features](Features-AI-Configuration.md): AI services, settings, permissions and what is sent to an AI service
* [AI Assistant](Features-AI-Assistant.md): Asking questions, approving changes and managing conversations
* [AI Documents](Features-AI-Documents.md): Answers from your own documents
* [AI Usage and Limits](Features-AI-Usage-And-Limits.md): Limits per edition, tenant and user, and the usage report
* [Developing AI Agents](Features-AI-Developing-Agents.md): Adding tools to the assistant and writing your own agents
* [AI Technical Reference](Features-AI-Technical-Reference.md): Everything that is added to the solution, and notes for an upgrade
