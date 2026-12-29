# AI Documents

The [AI assistant](Features-AI-Assistant.md) can answer questions from your own documents, such as guides, policies and contracts. You upload the documents on the **Administration > AI documents** page. When a user asks a question, the assistant searches the documents by meaning and writes the answer from the parts that it finds. This method is known as RAG (Retrieval-Augmented Generation).

<img src="images/features-ai-documents.png" alt="AI documents" class="img-thumbnail" />

## Requirements

* **SQL Server 2025 or Azure SQL.** The documents are searched with the `vector` type of the database. On an older version, everything else in ASP.NET Zero works and the page explains why documents can not be uploaded.
* An AI service with an **embedding model**. OpenAI, Azure OpenAI, Google Gemini and Ollama have such models, Anthropic does not. The model must be able to return 1536 numbers for a text. A model that can not do this is refused when you select it.

If you upgrade the database server later, run the `*.Migrator` project once, or select the embedding model again. The missing table is then created.

## Turning On the Documents

1. Check that your service has at least one model in `EmbeddingModels`. See [AI Services](Features-AI-Configuration.md#ai-services).
2. Log in as a host administrator and go to **Administration > Settings > AI**.
3. Select the **Embedding model of the AI documents** and save the settings. The model is tested with a real call before it is saved.

If no model is selected, AI documents are turned off. The setting is for all tenants, but every tenant has its own documents.

## Uploading Documents

1. Log in to the tenant and go to **Administration > AI documents**.
2. Click **Upload documents** and select one or more files. **.docx**, **.md**, **.pdf** and **.txt** files up to 10 MB are supported.
3. Wait until the status is **Ready**. The documents are indexed in the background, and the page is refreshed until they are ready.
4. Open the **AI assistant** and ask a question about the document.

| Status | Meaning | What to do |
|---|---|---|
| **Waiting** | The document will be indexed soon. | If it does not change, check that the background jobs of the application run. |
| **Being indexed** | The parts are being sent to the embedding model. | |
| **Ready** | The assistant can use the document. | |
| **Failed** | The document could not be indexed. The reason is shown under the status. | Correct the problem, then select **Actions > Index again** or upload a new file. |
| **Must be indexed again** | The document was indexed with another embedding model. The assistant can not find it. | Select **Actions > Index again**. |

To update a document, delete the old one and upload the new one. If both of them are there, the assistant can read the old text.

### Documents That Give Good Answers

* **Text, not pictures.** Scanned pages do not contain text, so they can not be read. Use a program with text recognition (OCR) first.
* **One subject per document**, with a clear file name. The assistant shows the name to the user, and it uses the name in its answer.
* **Complete sentences.** The assistant gets small parts of a document. "The limit is 150 euros per night" is not useful if the word "hotel" is only in the title of the page. "The limit for a hotel is 150 euros per night" is better.
* **No old versions.** The assistant does not know which of two documents is valid.

## How an Answer Is Found

<img src="images/features-ai-assistant-sources.png" alt="An answer from documents" class="img-thumbnail" />

1. A document is divided into parts of up to 2,000 characters. Neighboring parts have about 200 characters in common, so a sentence between two parts is not lost.
2. The embedding model turns every part into a list of numbers that represents its meaning.
3. When a user asks a question, the assistant decides to search and writes a search text. The six parts with the closest meaning are sent to the model.
4. The model writes the answer. The names of the documents of these parts are shown under the answer.

The search is by meaning, not by word. The question "When do I have to send my receipts?" finds the sentence "Expense reports are due within 30 days", also if they are in two different languages. For the same reason, a search always returns the closest parts, even if they do not have the answer. This is why a document can be in the list although the answer does not need it.

## Changing the Embedding Model

The results of two embedding models can not be compared. After you select another model, all documents show **Must be indexed again**, and the assistant does not find them until then.

A warning at the top of the page shows the number of these documents. Click **Index them again** to index all of them. Documents are not indexed again automatically, because every indexing has a cost. Each tenant does this for its own documents.

## Who Can Get Answers From a Document

* Every tenant has its own documents. The documents of the host are only for the users of the host.
* **Everyone who can use the assistant can get answers from all documents of the tenant.** There is no permission for a single document. Do not upload a document that some of these users must not see. The page shows a warning about this above the documents.
* Seeing the page, uploading and deleting have separate [permissions](Features-AI-Configuration.md#permissions).

> The text of a document is sent to the embedding model when it is indexed, and the matching parts are sent to the model of the assistant with each question.

## Limiting the Documents

Use the **Maximum number of AI documents** feature to limit the documents of a tenant. You can set it for an edition or a single tenant. `0` means unlimited. The page shows how many documents are used, for example "5 of 100 documents".

The tokens that are used to index and search documents are counted in the monthly token limit of the tenant. They are not counted as requests of a user. See [AI Usage and Limits](Features-AI-Usage-And-Limits.md).

## For Developers

* The original files are saved with `IBinaryObjectManager`, like the other files of the application.
* The parts are saved in the `AppAiDocumentChunks` table and their embeddings in the `AppAiDocumentChunkEmbeddings` table. The second table is created only on a database that supports the `vector` type.
* The search compares the question with all parts of the tenant (`VECTOR_DISTANCE`). In our measurements with 1536 numbers per part, a search in 15,000 parts took about 30 ms on a developer computer.
* To let your own agent search the documents, see [Using the AI Documents](Features-AI-Developing-Agents.md#using-the-ai-documents).

### Supporting Another File Type

Add a class that implements `IAiDocumentTextReader` to the `*.Core` project. It is found automatically, and the page accepts the new file type. This example reads HTML files:

```csharp
public class HtmlAiDocumentTextReader : IAiDocumentTextReader, ITransientDependency
{
    public IReadOnlyList<string> FileExtensions => [".html", ".htm"];

    public string Read(byte[] content)
    {
        var html = Encoding.UTF8.GetString(content);

        return WebUtility.HtmlDecode(Regex.Replace(html, "<[^>]+>", " "));
    }
}
```

If the method throws an exception, the document gets the **Failed** status. The name of the class must contain `AiDocumentTextReader`, because classes are registered for an interface [by their names](https://aspnetboilerplate.com/Pages/Documents/Dependency-Injection).

### Using Another Vector Database

Implement `IAiEmbeddingStore` and replace the default one in the `PreInitialize` method of the `*.EntityFrameworkCore` module:

```csharp
Configuration.ReplaceService<IAiEmbeddingStore, MyAiEmbeddingStore>(DependencyLifeStyle.Transient);
```

| Method | What it must do |
|---|---|
| `IsSupportedAsync` | Return whether the database can be used. If not, documents can not be uploaded. |
| `PrepareAsync` | Create the table or the collection if it does not exist. It is called when an embedding model is selected. |
| `AddAsync` | Save the embeddings with the ids of their parts (`AiChunkEmbedding.ChunkId`). |
| `SearchAsync` | Return the closest parts of the documents of the given tenant and embedding model. |

> `IAiEmbeddingStore` does not have a delete method, because SQL Server deletes the embeddings together with their parts. In another database, check the ids that you find against the `AppAiDocumentChunks` table before you return them. Otherwise, the text of a deleted document can still be found.

## Troubleshooting

| Message | Reason |
|---|---|
| "The database can not store AI documents" | The database is older than SQL Server 2025. |
| "AI documents are turned off" | No embedding model is selected in the host settings. |
| "The model returns ... numbers for a text, but 1536 are needed" | The model can not be used for AI documents. Select another one. |
| "There is no text in the document" | The document contains only pictures, for example scanned pages. |
| "The document can not be read" | The file is damaged or protected with a password. |
| The assistant does not find an answer that is in a document | Check the status of the document, and see [Documents That Give Good Answers](#documents-that-give-good-answers). |

## Next

* [AI Usage and Limits](Features-AI-Usage-And-Limits.md)
