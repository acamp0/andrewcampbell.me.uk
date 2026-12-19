---
title: VSCode Continue plugin
date: 2026-12-19
tags:
  - tech/llm
  - vscode
growth_stage: budding
publish: true
related_links: []
product_note: What is the continue plugin and when would you consider using it?
last_reviewed: 2026-12-19
---
**Plugin URL:** https://marketplace.visualstudio.com/items?itemName=Continue.continue
## Gemma12b description of the Continue plugin

> The Continue plugin is an open-source AI code assistant that integrates directly into your IDE (like VS Code or JetBrains). Unlike standard chat interfaces, it lives inside your development environment, allowing it to "see" your entire project structure, codebase, and active files. It acts as an interactive bridge between the developer and the LLM, providing features like inline code generation, automated refactoring, and a conversational chat sidebar that can answer questions about your specific local files.

> You would use Continue because it drastically reduces the "context-switching" cost of software development. Instead of copying and pasting code into a browser, you can highlight a block of code and ask Continue to "fix this bug," "write a unit test," or "refactor this function" while it maintains a deep understanding of your project's unique variables, library dependencies, and file architecture. It transforms the LLM from a general-purpose tool into a project-aware collaborator that can actually help you build and maintain a complex codebase.

## Plugin modes

Continue comes with three selectable modes in which a model can run. The conceit is that as you go through a development lifecycle you progress from chat, through plan and into agent. It's worth noting that the same model sits underneath each of these, so the main different is the toolset available to the model in each.
### chat mode

Chat mode is intended for conceptual exploration and learning. You can ask it to explain what a block of code is doing, ask for advice on how to fix an error, or discuss how to make a piece of code more efficient. It's designed for iterative problem solving and landscape exploration.
### plan mode

Plan mode is intended for codebase exploration, implementation planning, issue investigation and architecture analysis. In this mode the model only has access to read-only tools. It is optimised for gathering context, synthesising information and helping you to decide on an optimal approach.

### agent mode

In agent mode the model can act on your behalf, creating new files, exiting existing files and running terminal commands. Once you've nailed down your approach and written your specification, this is the model that will set up your directory and start generating code.