# Road Map

We are constantly getting feedbacks from our customers to improve ASP.NET Zero. Here, **some** of the features will be implemented in the next versions:


-   **AI SDK:** A first-class AI layer for your application, built on `Microsoft.Extensions.AI`:
    -   Agents as plain C# classes with instructions, tools and typed structured output
    -   Tools that require human approval before they run
    -   One API for OpenAI, Azure OpenAI, Anthropic, Google Gemini, Ollama and other OpenAI-compatible providers, with automatic failover between them
    -   Streaming chat components for the Angular, React and MVC UIs
    -   Conversation memory stored per user and per tenant
    -   Embeddings, vector stores and document search (RAG), so agents can answer from your own data
    -   Image generation, text-to-speech and transcription
    -   Multi-tenancy aware: AI features, provider settings, usage limits and usage reports per tenant and edition
    -   Test fakes for agents and models, so AI features can be unit tested without calling a provider
    -   Power Tools support for generating agents and tools
-   AI Code generation via ABP Studio
-   Power Tools: Custom page and component templates
-   Upgrade to TypeScript 7
-   Tenant login page customization
-   Code Analysis Rules
-   Coupon for Subscriptions
-   Send error messages via email
-   PayPal recurring payments
-   Improvements on current features
-   More tutorials, examples & video courses

We are adding new items here as we clarify them. All these features and
**much more** will be available also for current customers in their
upgrade period.

Notes:

- Major features are only being developed for the ASP.NET Core based
  project types (ASP.NET Core & jQuery, ASP.NET Core & Angular and, since
  v15.1, ASP.NET Core & React). See [version comparison table](Version-Differences.md) for more.
- The items on road map are subject to change based on customer
  feedbacks and our internal decisions.
