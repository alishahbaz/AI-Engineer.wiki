# Projects

If you want to show employers that you can do AI engineering, projects are one of the best ways to prove it.

Below are three strong project ideas that map directly to the most common applied AI use cases:

1. **RAG / knowledge system**
2. **Agent with tool use**
3. **Deployed AI application**

These projects are intentionally practical.

You do not need to build something perfect.

You need to build something that demonstrates:

- system design
- data handling
- reliability
- deployment thinking
- communication

---

## Project 1: RAG Knowledge Assistant

### Goal

Build a system that lets users ask questions about a specific knowledge base and receive grounded answers with sources.

### Example use cases

- HR policy assistant
- product documentation bot
- internal wiki assistant
- legal document assistant

### Architecture

```mermaid
flowchart LR
  D[PDFs or docs] --> C[Chunking]
  C --> E[Embedding]
  E --> V[(Vector store)]
  Q[User question] --> R[Retrieval]
  V --> R
  R --> L[LLM prompt]
  Q --> L
  L --> A[Answer with sources]
```

### What to build

- a simple web UI or CLI
- upload documents
- chunk and embed them
- store them in a vector database
- retrieve relevant chunks for a question
- generate an answer using the retrieved context
- show citations or source references

### Suggested stack

- Python
- FastAPI or Flask
- an embedding model
- a vector store such as Chroma, FAISS, or a hosted vector DB
- an LLM API
- simple front end

### Success criteria

- answers are grounded in the uploaded documents
- the system says when it does not know
- the UI shows which chunks were used
- you can explain how retrieval quality affects answer quality

### Interview talking points

- why you chose a chunk size
- how you handle irrelevant retrieval
- how you reduce hallucination
- how you would improve retrieval quality
- how you would add evaluation

---

## Project 2: Data Analyst Agent

### Goal

Build an agent that can answer questions about a dataset by using tools.

### Example use cases

- sales analytics assistant
- support ticket analyst
- marketing data assistant
- internal business intelligence helper

### Architecture

```mermaid
flowchart TD
  Q[Question] --> P[Planner]
  P --> SQL[SQL tool]
  P --> PY[Python or code tool]
  P --> V[Chart tool]
  SQL --> R[Results]
  PY --> R
  V --> R
  R --> E{Enough?}
  E -- No --> P
  E -- Yes --> A[Insight + visualization]
```

### What to build

- give the agent access to a dataset
- allow it to query the data
- allow it to run basic analysis
- allow it to create a simple visualization
- return a clear insight

### Example tools

- SQL query tool
- pandas tool
- chart generation tool
- file output tool
- summary tool

### Suggested stack

- Python
- DuckDB, SQLite, or a small database
- pandas or polars
- Matplotlib or Plotly
- an agent framework or custom loop
- FastAPI for a simple interface

### Success criteria

- the agent can answer at least 5 meaningful questions
- it uses more than one tool
- it can show when the data is insufficient
- the output includes both explanation and evidence

### Interview talking points

- how you prevent the agent from guessing
- how you validate tool outputs
- how you limit steps and cost
- how you would test correctness
- how you would add human approval for sensitive actions

---

## Project 3: Deployed AI Developer Assistant

### Goal

Build a small AI application that helps engineers ship code faster, then deploy it properly.

This maps to the use case of helping engineers get code shipped in hours instead of weeks.

### Example features

- explain a function or file
- suggest tests
- review a diff
- generate a commit message
- check for common issues
- run a simple linter or static check

### Architecture

```mermaid
flowchart LR
  User[Developer] --> API[FastAPI service]
  API --> Agent[AI agent]
  Agent --> Tools[Repo, tests, linter]
  Agent --> LLM[LLM]
  API --> Logs[Structured logs and traces]
  API --> Monitor[Cost and alerting]
  User --> UI[Simple web UI or CLI]
```

### What to build

- a simple API service
- a small agent or workflow
- integration with a repository or codebase
- logging of prompts and tool calls
- basic monitoring or cost tracking
- containerized deployment

### Suggested stack

- Python
- FastAPI
- Docker
- a simple vector store or file-based context
- an LLM API
- basic logging with structured output
- optionally Kubernetes or a hosted deployment

### Success criteria

- the app is deployed somewhere real
- you can see logs and traces
- you can explain how to debug a bad output
- you can explain cost controls
- you can explain the security boundaries

### Interview talking points

- how you made the system safe to run on code
- how you limited what the agent could do
- how you monitored cost and performance
- how you would scale it
- how you would add evaluation for code suggestions

---

## Why these 3 projects are strong

Together, they show:

- you can build **RAG**
- you can build **agents with tools**
- you can **deploy and operate** a real system

That is a very compelling AI engineering portfolio.

---

**Next:** [Roadmap](Roadmap)  
**Back to:** [Deployment and Ops](Deployment-and-Ops)
