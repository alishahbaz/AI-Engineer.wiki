# Skill Stack

The AI engineering skill stack is best understood in **three tiers**.

The order matters.

If you skip the bottom tier, you will often waste time relearning basics later.

```mermaid
flowchart TD
  T1["Tier 1: Foundations<br/>Python, Git/CLI/Linux, APIs"] --> T2["Tier 2: Applied AI Skills<br/>Embeddings, Vector Search, RAG, Agents"]
  T2 --> T3["Tier 3: Ship and Operate<br/>Containers, Kubernetes, Observability, Monitoring"]
```

## Tier 1: Foundations

This is not AI-specific, but you cannot build reliably without it.

You need:

- **Python**
  - enough fluency to read, modify, and debug code
  - important because many AI libraries use Python

- **Git**
  - version control
  - collaboration
  - sharing work with others

- **CLI and Linux basics**
  - many AI tools run on Linux
  - you need to understand the environment where agents and apps deploy

- **APIs**
  - how software talks to other software
  - essential for calling models, tools, and services
  - you will deal with responses, rate limits, errors, and structured data

[Learn more in Foundations](Foundations)

## Tier 2: Applied AI skills

This is where AI-specific system design starts.

Key areas:

- **Embeddings**
  - converting text into numerical representations
  - allowing systems to understand meaning, not just keywords

- **Vector search**
  - searching by similarity
  - critical for retrieving relevant information

- **RAG**
  - Retrieval-Augmented Generation
  - grounding model answers in your own data

- **Agents and tool use**
  - systems that can decide what to do next
  - call tools
  - observe results
  - keep looping until the task is complete

[Learn more in RAG and Embeddings](RAG-and-Embeddings)  
[Learn more in Agents and Tools](Agents-and-Tools)

## Tier 3: Deployment and operations

To create real value, the system has to leave your laptop.

This tier includes:

- **Containerization**
  - packaging your app or agent so it can run in different environments

- **Kubernetes**
  - orchestration
  - scaling
  - managing workloads

- **Observability**
  - understanding what the agent did and why
  - tracing model calls, tool calls, and decisions

- **Monitoring**
  - cost
  - performance
  - security
  - reliability

[Learn more in Deployment and Ops](Deployment-and-Ops)

## The most common mistake

Skipping Tier 1.

Many people jump straight into agents or deployment before they understand:

- how data is handled
- how APIs work
- how the system is deployed
- how to debug the environment

That leads to slow, fragile learning.

## How to use this skill stack

Do not try to learn everything perfectly at once.

A good approach is:

1. build a solid foundation
2. make one RAG project
3. make one agent project
4. deploy something simple with monitoring
5. iterate and improve

The goal is not to know every detail on day one.

The goal is to build in the right order.

---

**Next:** [Foundations](Foundations)  
**Back to:** [Home](Home)
