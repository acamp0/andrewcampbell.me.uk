---
title: Create a persistent custom model
date: 2026-12-01
tags:
  - tech/llm
growth_stage: seedling
publish: true
related_links: []
product_note: Explanation of how to build a custom model using Ollama syntax. The specific example shows how to build a model with an increased context window limit.
last_reviewed: 2026-12-01
---

If you need per-model variables or customisations, it may be worth creating your own custom persistent model rather than setting those variables at runtime every time you spin up an LLM session.

# Method

1. Open **PowerShell** or **Command Prompt** and create a new folder for your configuration, then create a plain text file named `Modelfile` (with no `.txt` extension):

```
    mkdir C:\custom-models\gemma4-e4b-32k
    cd C:\ollama-models\gemma4-e4b-32k
    notepad Modelfile
```

2. In this example we'll set the total context window variable for gemma4:e4b to a nice high number (32768 megabytes) so it can hold all our constitution and specification context while working on the code for our site.
   Paste the following configuration into Notepad (adjust `gemma4:e4b` if your local tag differs—check with `ollama list`) and save the file:

```
    FROM gemma4:e4b
    
    # Expand total context window (input + thinking + output) to 16k tokens
    PARAMETER num_ctx 16384
    
    # Remove output token cap so responses never cut off mid-sentence
    PARAMETER num_predict -1
    
    # Google's recommended sampling values for Gemma 4 to prevent thought loops
    PARAMETER temperature 1.0
    PARAMETER top_p 0.95
    PARAMETER top_k 64
```

3. Build and run your custom model variant in PowerShell:

```
    ollama create gemma4-e4b-16k -f .\Modelfile
    ollama run gemma4-e4b-16k
```


