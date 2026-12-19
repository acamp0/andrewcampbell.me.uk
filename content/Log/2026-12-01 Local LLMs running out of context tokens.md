My GTX 1070 and its 8GB of VRAM means I'm restricted to quantized 12b models at the absolute maximum, and preferably smaller. I'm using an approach where the more capable gemma:12b assists me as architect in writing the specifications, while gemma:e4b will help with more straightforward tasks like coding to a spec.

I realised early on that LLM responses were being truncated partway through, which was incredibly frustrating. I suspected that I was running out of context memory and wondered if this would spell the end for local LLMs on the project. However, I was seeing something that didn't make sense to me. My 12b model was getting further through its answer than my e4b model. If the reason was pure context space surely it should be the other way round? Something else was going on here.

I tried to solve it with web searches but they arn't what they used to be (Stack Overflow seems to have disappeared from web search results) and in the end I enlisted the help of Gemini. It slightly tarnished my purist vision of building the whole portfolio using only local LLMs but I'm a pragmatist, and without resolving this problem the project wasn't going anywhere fast.
## Gemini's explanation
> Your intuition about VRAM is right—**Gemma 4 E4B** uses roughly half the VRAM of **Gemma 4 12B** (around 3.2–4.5 GB vs. 6.7–8.1 GB at 4-bit quantization) and can hold a much larger KV cache inside your 8GB GTX 1070.
>The mid-sentence cutoffs are almost certainly caused by **output token limits and internal "thinking" tokens**, rather than running out of VRAM:
>...
> ## How to Fix the Cutoffs
> **Increase `max_tokens` (`num_predict`):** In your local runner's settings, raise the maximum output token limit (e.g., to `8192` or `-1` for unlimited) so internal thinking tokens don't starve your final response.

I'll save the full explanation of the issue and the fix for a Vault post on [[output and internal token limits]] but the upshot is that Ollama sets a default cap on model token usage, and all the model's thinking and output eats into that limit. If you've ever seen a model reasoning through your request in the command line you'll know how long that can be - often multiple times the length of the final output. And because lower-parameter models get caught in more loops and do more self-correction they actually run out of tokens before higher-parameter models where the reasoning is usually more concise.

The solution was to [[create a persistent custom model]] with the total context window set as high as my system could reasonably handle without overflowing too much into RAM. This means setting the token limit differently per model based on how much space the base model takes up in memory.

I tested this by loading my [[constitution.md]], my [[manifesto.md]] and my strategy page [[specification.md]] into context and asking gemma:12b to complete the truncated strategy document. With a big sigh of relief I watched as the LLM made it to the end of the spec and asked me what we were doing next.
## Learnings:
- Input tokens, thinking tokens and output tokens are all separate things sharing a context space.
- The LLM model manager may set default values for context space, and it's worth understanding what those values are and how you might need to customise them for your specific setup
- Overflowing the total context space usually results in a model crash. Truncated text with no crash is a sign that you've hit once of those pre-set values.
- With constrained resources you can't hide from optimisation, you have to get a little bit technical and understand what's going on under the hood.
- Building your own Persistent Custom Model is really simple and not something to be scared of.
