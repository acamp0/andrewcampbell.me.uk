---
title: output and internal token limits
date: 2026-12-01
tags:
  - tech/llm
growth_stage: seedling
publish: true
related_links: []
product_note: Explanation of what output and internal tokens are and what it means for a limit to be applied.
last_reviewed: 2026-12-01
---

# Internal tokens
The Gemma models have a build-in *reasoning mode* where the model writes internal reasoning before generating the visible answer. This internal reasoning counts toward token usage and can often be a much more significant source of token burn than the eventual output.

If you've ever chatted to an LLM in the terminal window you'll have seen this, but if you're using a plugin like Continue on VSCode the 'thinking' will be invisible to you. Only the output is displayed in the UI.

Ollama sets a default maximum number of tokens that a model can use, and when it hits that maximum thoughts or responses are cut-off mid-sentence.