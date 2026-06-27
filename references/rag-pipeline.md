# RAG pipeline — indexing and querying

A RAG app in Haystack 2.x is two pipelines: one to **index** documents, one to **query**.

## Install

```bash
pip install haystack-ai          # core
# integrations live in separate packages, e.g.:
# pip install sentence-transformers   # for local embedders
```

## Indexing pipeline (write documents into a store)

```python
from haystack import Pipeline, Document
from haystack.document_stores.in_memory import InMemoryDocumentStore
from haystack.components.embedders import SentenceTransformersDocumentEmbedder
from haystack.components.writers import DocumentWriter

store = InMemoryDocumentStore()

indexing = Pipeline()
indexing.add_component("embedder", SentenceTransformersDocumentEmbedder())
indexing.add_component("writer", DocumentWriter(document_store=store))
indexing.connect("embedder.documents", "writer.documents")

indexing.run({"embedder": {"documents": [
    Document(content="Haystack is an AI orchestration framework."),
    Document(content="It supports RAG, agents, and search."),
]}})
```

For files (PDF, txt, md) add converters + a splitter before the embedder:
`*Converter` → `DocumentSplitter` → `*DocumentEmbedder` → `DocumentWriter`.

## Query / RAG pipeline

```python
from haystack import Pipeline
from haystack.components.embedders import SentenceTransformersTextEmbedder
from haystack.components.retrievers.in_memory import InMemoryEmbeddingRetriever
from haystack.components.builders import ChatPromptBuilder
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage

template = [ChatMessage.from_user(
    "Given these documents, answer the question.\n"
    "Documents:\n{% for doc in documents %}{{ doc.content }}\n{% endfor %}\n"
    "Question: {{ question }}\nAnswer:"
)]

rag = Pipeline()
rag.add_component("text_embedder", SentenceTransformersTextEmbedder())
rag.add_component("retriever", InMemoryEmbeddingRetriever(document_store=store))
rag.add_component("prompt_builder", ChatPromptBuilder(template=template, required_variables="*"))
rag.add_component("llm", OpenAIChatGenerator(model="gpt-4o-mini"))

rag.connect("text_embedder.embedding", "retriever.query_embedding")
rag.connect("retriever.documents", "prompt_builder.documents")
rag.connect("prompt_builder.prompt", "llm.messages")

question = "What is Haystack?"
result = rag.run({
    "text_embedder": {"text": question},
    "prompt_builder": {"question": question},
})
print(result["llm"]["replies"][0].text)
```

## Key points

- **Embedder pairs**: use a `Document` embedder when indexing, a `Text` embedder when
  querying — they must use the **same model**.
- **Retriever must match the store**: `InMemoryEmbeddingRetriever` for
  `InMemoryDocumentStore`; other stores (Chroma, Qdrant, Pinecone, Weaviate, pgvector,
  Elasticsearch/OpenSearch) ship their own retriever in a `xxx-haystack` integration package.
- **`ChatPromptBuilder`** uses Jinja2 templating over `ChatMessage`s. Set
  `required_variables="*"` to fail fast on missing variables.
- Pass the same input to multiple components in one `run()` call (e.g. `question` goes to
  both the embedder and the prompt builder).
