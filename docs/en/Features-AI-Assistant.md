# AI Assistant

The **AI assistant** page is a chat that knows the data of your application. Users ask questions in their own language, and the assistant uses the application services to find the answer. See [Setting Up the AI Features](Features-AI-Configuration.md) to turn it on.

<img src="images/features-ai-assistant.png" alt="AI assistant" class="img-thumbnail" />

## Asking a Question

1. Click **AI assistant** in the menu.
2. Write your question and press **Enter**. **Shift+Enter** starts a new line.
3. The answer is shown while it is written. Click **Stop** if you do not need the rest. The part that arrived is kept.
4. Write the next question in the same conversation. The assistant remembers the previous messages, so "And which of them are in Finance?" works.
5. Click **New conversation** for a new subject. A short conversation gives better answers and uses fewer tokens.

Some examples:

| You want to | You can write |
|---|---|
| Find people | Which users do we have, and what are their roles? |
| Check the organization | Which organization units have no members? |
| Read a document | How many days of paid leave can I carry over to the next year? |
| Catch up | Summarize my unread notifications. |
| Make a change | Create an organization unit named Marketing and add Emma and Daniel to it. |

> A model can give a wrong answer. The page reminds the users of this. Do not use an answer for an important decision without checking it.

### Parts of an Answer

| Part | Meaning |
|---|---|
| Labels above the answer, for example `User_GetUsers` | The data that was read for this answer. If there is no label, the model answered without the data of your application. |
| **Documents that were read for this answer** | The names of the [AI documents](Features-AI-Documents.md) that the assistant found. Open them to check an important detail. |
| **Try again** | Writes the last answer again, for example after an error. |

<img src="images/features-ai-assistant-sources.png" alt="An answer from documents" class="img-thumbnail" />

### Conversations

Your conversations are listed on the left. The first question becomes the title. Use the icons to rename or delete a conversation, and the search box to find an old one. Every user sees only their own conversations. An administrator can not read them on this page.

## Approving Changes

The assistant never changes data by itself. When it needs to change something, the chat shows a card with the name of the change and its values:

<img src="images/features-ai-assistant-approval.png" alt="Approval card" class="img-thumbnail" />

* **Approve** runs the change, and the assistant completes its answer.
* **Reject** does not run it. The assistant learns that you refused.
* If you write a new message without a decision, the request is closed and can not be approved later.

A task can have more than one step. For example, the assistant first creates an organization unit and then adds the users to it. You approve each step.

Check the values before you approve. They are saved on the server when the assistant asks, and the browser only sends the decision, so the values can not be changed on the way. The permission of the user is checked again when the change runs.

## What the Assistant Can Do

The assistant works for the signed-in user. It can use a tool only if the user has the permission of that tool, and it only gets the data of the tenant of the user.

| Tool | Permission | Asks for approval |
|---|---|---|
| Searching AI documents | - | |
| Reading the notifications of the user | - | |
| Listing users | **Users** | |
| Listing roles | **Roles** | |
| Listing organization units and their users | **Organization units** | |
| Listing editions | **Editions** | |
| Unlocking a user | **Users > Unlock** | Yes |
| Creating and renaming an organization unit | **Organization units > Managing organization tree** | Yes |
| Adding users to an organization unit | **Organization units > Managing members** | Yes |

You can add the methods of your own application services. See [Developing AI Agents](Features-AI-Developing-Agents.md).

In this example, the user does not have the **Users** permission. The assistant can not list the users, but it can still answer from the documents:

<img src="images/features-ai-assistant-permissions.png" alt="The assistant respects the permissions of the user" class="img-thumbnail" />

## For Administrators

### Seeing What the Assistant Did

When the assistant uses an application service, the call is written to **Administration > Audit logs** like any other call of this service, with the user, the parameters and the time. In the details of an audit log, **Custom data** shows that the call came from the assistant and the id of the conversation, for example `Assistant: OrganizationUnit_CreateOrganizationUnit (conversation: 0b0e7a52-6c1d-4f0e-9a43-2f6a8f1d2c11)`.

* All of these audit logs of a conversation have the same conversation id. Use it to find the calls that the assistant made in one conversation, also the changes that the user approved.
* The details also show the **Trace id** of the request. All audit logs of one request have the same trace id. The decision about an approval card is a separate request, so an approved change has another trace id than the calls before the card. To follow a question together with its approved changes, use the conversation id.
* If you collect traces with OpenTelemetry, you find the request in your monitoring tool with its trace id. See [Traces](Features-AI-Developing-Agents.md#traces).

The questions, the answers and the searches in the AI documents are not written to the audit logs. If you add your own [tool class](Features-AI-Developing-Agents.md#writing-a-tool-class), its calls are not written either.

### Keeping Conversations

By default, conversations are kept until the user deletes them. To delete them automatically, set **Delete AI conversations after (days)** in **Administration > Settings > AI**. The time is counted from the last message, and old conversations are deleted every hour.

* A deleted conversation is really deleted from the database. It is not a soft delete.
* Conversations are a part of the **personal data** that a user can download.
* They are deleted when the data of a user is deleted.

### Limits

* A message can have 8,000 characters.
* A user can get two answers at the same time.
* You can limit the number of requests and tokens. See [AI Usage and Limits](Features-AI-Usage-And-Limits.md).

### Using a Proxy

The answer is sent as [server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) from the `/AiChat/Stream` address, or `/App/AiChat/Stream` in the MVC project. If the answer appears all at once instead of word by word, a proxy between the browser and the application is buffering it. Turn off response buffering and compression for this address in the proxy. The application sends the `X-Accel-Buffering: no` header, so nginx does not buffer it.

## Troubleshooting

| Problem | Reason |
|---|---|
| The **AI assistant** menu is missing | The assistant is not enabled in the host settings, the edition of the tenant does not have the [**AI assistant** feature](Features-AI-Usage-And-Limits.md#turning-ai-off-for-an-edition), or the user does not have the permission. |
| The assistant says that it can not read something | The user does not have the permission, or there is no tool for it. |
| "You reached your AI request limit for today" | See [AI Usage and Limits](Features-AI-Usage-And-Limits.md). |
| "This request is already answered, or the conversation continued without it" | The approval card was answered in another tab, or a new message was written. Ask for the change again. |
| "The AI service did not accept the message" | The conversation is too long for the model, or the service refused the content. Start a new conversation. If a new conversation gets the same message, the name of the model or the deployment is probably wrong. See [Setting Up the AI Features](Features-AI-Configuration.md#troubleshooting). |
| "The connection was lost before the answer was complete" | Click **Try again**. If it happens often, check the timeout of your proxy. |

For the errors of an AI service, see [Setting Up the AI Features](Features-AI-Configuration.md#troubleshooting).

## Next

* [AI Documents](Features-AI-Documents.md)
