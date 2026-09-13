# RAG and Embeddings

This is one of the most important applied AI areas for AI engineers.

RAG stands for **Retrieval-Augmented Generation**.

It lets a model answer questions using information that it was not necessarily trained on.

That is extremely useful for:

- company policies
- internal docs
- legal documents
- product manuals
- support articles
- private datasets

## Why RAG matters

A large language model may not know your internal data.

If you ask it a question about your company and it does not have access to your documents, it may:

- guess
- hallucinate
- give a generic answer

RAG helps fix that by giving the model **grounded context** before it answers.

## What are embeddings?

An **embedding** is a numerical representation of text.

Instead of matching keywords, embeddings help a system understand **meaning**.

For example:

- “Kubernetes”
- “containers”
- “orchestration”

These may be related in meaning, even if they are not identical words.

Embeddings let you search by similarity.

## Vector search

When text is converted into embeddings, it can be stored in a **vector store** or **vector database**.

Then you can search by asking:

> Which chunks are most similar to this question?

That is **vector search**.

## How RAG works

A typical RAG pipeline looks like this:

```mermaid
flowchart LR
  D[Documents] --> C[Chunk documents]
  C --> E[Create embeddings]
  E --> V[(Vector store)]
  Q[User question] --> R[Retrieve relevant chunks]
  V --> R
  R --> CTX[Build LLM context]
  Q --> CTX
  CTX --> A[Grounded answer]
```

### Step by step

1. **Documents come in**
   - PDFs
   - markdown
   - web pages
   - internal docs

2. **Documents are chunked**
   - split into smaller pieces
   - sized to fit the model context and retrieval system

3. **Chunks are embedded**
   - converted into vectors
   - stored in a vector database

4. **User asks a question**
   - the question is also embedded or used for retrieval

5. **Relevant chunks are retrieved**
   - the system finds the most useful pieces of information

6. **Context is sent to the LLM**
   - the question plus retrieved context goes into the prompt

7. **The model answers**
   - ideally using only the provided context
   - producing a grounded, more accurate response

## Sequence view

```mermaid
sequenceDiagram
  participant U as User
  participant A as App
  participant V as Vector DB
  participant L as LLM
  U->>A: Ask a question
  A->>V: Retrieve relevant chunks
  V-->>A: Matching context
  A->>L: Send question + context
  L-->>A: Grounded answer
  A-->>U: Return answer
```

## Why RAG is so common

Almost every organization experimenting with AI wants some version of RAG.

Examples:

- HR assistant for company policies
- hospital documentation helper
- customer support chatbot
- legal research assistant
- product knowledge bot

Even if you are not using embeddings in a specific case, understanding RAG-style thinking is still valuable:

- retrieve relevant information
- give it to the model
- get a grounded result

## Key concepts to understand

- document chunking
- embedding models
- similarity search
- top-k retrieval
- prompt design for retrieval context
- citation or source attribution
- handling missing or irrelevant context
- reducing hallucination

## Practical checklist

- [ ] I can explain what an embedding is
- [ ] I understand why vector search is useful
- [ ] I can explain the RAG pipeline in simple terms
- [ ] I know why chunk size matters
- [ ] I understand how retrieved context improves answers
- [ ] I can describe a basic RAG project from start to finish

---

**Next:** [Agents and Tools](Agents-and-Tools)  
**Back to:** [Skill Stack](Skill-Stack)
