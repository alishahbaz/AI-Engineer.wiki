# Agents and Tools

Agents are one of the most in-demand applied AI skills right now.

They allow systems to move from **answering questions** to **doing things**.

## Workflow vs agent

A **workflow** usually follows a predefined path.

Example:

- Step A
- Step B
- Step C

An **agent** is different.

An agent can:

- decide what to do next
- call tools
- observe results
- make another decision
- repeat until the task is done

```mermaid
flowchart TD
  G[Goal] --> D[Decide next action]
  D --> T[Call tool]
  T --> O[Observe result]
  O --> E{Done?}
  E -- No --> D
  E -- Yes --> A[Return final answer]
```

## Why agents are important

Agents can perform multi-step tasks, such as:

- querying a database
- reading the results
- deciding whether more data is needed
- generating a chart
- summarizing findings
- taking the next action

That is powerful.

But it is also risky if done poorly.

## What good agent engineering looks like

A strong AI engineer does not just say:

> make it an agent

They think carefully about:

- what tools are available
- what the agent is allowed to do
- how to observe intermediate steps
- how to recover from errors
- how to stop the agent when it is done
- how to evaluate whether the final result is good
- how to log and debug the whole loop

## Core agent concepts

### Tools

Tools are capabilities the agent can use, such as:

- SQL query
- web search
- calculator
- file reader
- code executor
- API client
- chart generator

### Memory

The agent may need:

- short-term memory for the current task
- long-term memory for user preferences or past interactions

### Guardrails

Guardrails help keep the agent safe and reliable.

Examples:

- allowed tools only
- restricted data access
- input validation
- output filters
- cost limits
- step limits
- confirmation before risky actions

### Observation

The agent should be able to see:

- tool outputs
- errors
- intermediate reasoning
- final decisions

If you cannot observe the agent, you cannot trust it.

## Why loops matter

The hard part is not building a one-shot demo.

The hard part is building loops that are:

- reliable
- debuggable
- safe
- efficient
- scalable

If you can do that, you are doing real AI engineering.

## Practical checklist

- [ ] I can explain the difference between a workflow and an agent
- [ ] I can describe an agent loop in simple terms
- [ ] I understand what tool use means
- [ ] I know why guardrails are important
- [ ] I understand why observability matters
- [ ] I can sketch a basic agent architecture

---

**Next:** [Deployment and Ops](Deployment-and-Ops)  
**Back to:** [RAG and Embeddings](RAG-and-Embeddings)
