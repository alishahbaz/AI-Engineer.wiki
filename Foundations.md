# Foundations

This is Tier 1.

These are the basics that are not strictly AI-specific, but they are essential if you want to build AI systems well.

```mermaid
flowchart TD
  P[Python] --> AI[Read, modify, and debug AI code]
  G[Git, CLI, Linux] --> COL[Share code and operate where agents run]
  A[APIs] --> CONNECT[Connect models, tools, and services]
  AI --> READY[Foundation for AI engineering]
  COL --> READY
  CONNECT --> READY
```

## 1. Python

You do not need to be a Python wizard.

But you do need to be fluent enough to:

- read code
- understand what an AI coding assistant wrote
- modify code
- debug problems
- work with common libraries

Why this matters:

- many AI and machine learning tools are built on Python
- packages like PyTorch and TensorFlow use Python
- even when AI tools generate code for you, you still need to understand what that code is doing

### What to learn

- variables, functions, loops, conditionals
- lists, dictionaries, sets
- modules and packages
- basic error handling
- working with JSON
- calling APIs from Python
- using notebooks or scripts to experiment

### Good goal

You should be able to look at 30–80 lines of Python code and understand:

- what it does
- where data comes from
- where data goes
- what might fail

---

## 2. Git, CLI, and Linux

If you are building projects, you need to be able to:

- version your work
- share your code
- operate on the command line
- understand the operating system environment

Many AI tools and deployment environments use Linux under the hood.

### Why this matters

- you will create projects and directories
- you will share code with others
- you will deploy agents and applications
- you will often work in terminal environments

### Git basics

You should know how to:

- initialize a repository
- commit changes
- create branches
- pull and push
- resolve basic conflicts
- write clear commit messages

### CLI and Linux basics

You should feel comfortable with:

- navigating directories
- creating and moving files
- permissions
- environment variables
- running scripts
- basic networking concepts
- reading logs

### Good goal

You should be able to clone a repository, start a simple app, and debug basic environment issues without getting completely stuck.

---

## 3. APIs

APIs are how different pieces of software talk to each other.

In AI engineering, APIs are everywhere.

You will use APIs to:

- call a model
- send prompts
- receive responses
- access tools
- retrieve data
- manage rate limits
- handle errors

### Why this matters

Almost every AI product is built on structured communication between:

- your application
- the model
- data services
- external tools
- backend systems

### Core API ideas to understand

- HTTP methods
- request and response bodies
- headers
- JSON
- status codes
- authentication
- rate limiting
- timeouts and retries
- error handling

### A simple AI pattern

Your app:

1. sends a prompt to a model API
2. receives a response
3. formats it
4. sends it to the user
5. logs the interaction

That pattern repeats in many AI systems.

### Good goal

You should be able to call an API from Python or `curl`, inspect the response, and handle at least one error case.

---

## Foundations checklist

Use this as a self-check:

- [ ] I can write simple Python scripts
- [ ] I can read generated Python code and explain what it does
- [ ] I can use Git for version control
- [ ] I am comfortable in the command line
- [ ] I understand basic Linux environment concepts
- [ ] I can make an API call and handle the response
- [ ] I understand JSON and basic error handling

If you can check most of these, you are ready to move into the applied AI tier.

---

**Next:** [RAG and Embeddings](RAG-and-Embeddings)  
**Back to:** [Skill Stack](Skill-Stack)
