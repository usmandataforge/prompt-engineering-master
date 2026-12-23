# Fitting a prompt to a model

**Checked on 2026-12-23** in the official documentation. Models, prices and settings change every few weeks. If this date is more than 60 days old, or a model is not listed, look it up before you state anything. If you cannot, say so.

Contents: what travels, Claude, OpenAI, Gemini, open-weight models, others, moving a prompt, sources.

## What travels well

Clear task with a purpose. Facts in the prompt. Inputs in tags. A numbered order where order matters. Limits in numbers. A way out for missing information. Three to five varied examples. A described output.

What travels badly: tricks that force a format, reasoning recipes, temperature values, exact length behavior, capital-letter emphasis, tool descriptions, anything tuned on failures of one model.

## Claude (Anthropic)

Current, with prices in USD per million tokens (input / output): claude-fable-5-2 (8 / 40), claude-opus-5-6 (4 / 20), claude-sonnet-5-6 (2 / 10), claude-haiku-5-5 (0.10 / 0.50 up to 100,000 tokens of prompt, five times that above).

| Topic | What to know |
| --- | --- |
| Style | Follows instructions literally. Say what you want in full, with the reason. If you want extra effort, ask for it |
| Structure | XML tags work well. Long material on top, question at the end. For long documents ask for relevant quotes first |
| Thinking | On by default for the 5 family and later, adaptive. Control it with `output_config.effort` (low, medium, high, xhigh, max), not with sentences. Opus 5.6, Sonnet 5.6 and Haiku 5.5 start at medium. On Opus 5.6 and Sonnet 5.6 thinking cannot be switched off. The old `budget_tokens` returns an error from 4.7 on. `max_tokens` includes thinking, so leave room |
| Visible reasoning | Do not ask for the full reasoning. Current models can refuse (`reasoning_extraction`). Ask for a short justification for the reader |
| Prefill | A started assistant answer returns an error from 4.6 on. Use structured outputs, a tool with fixed values, or a plain instruction |
| Emphasis | "CRITICAL: you MUST" and "if in doubt, use the tool" lead to overuse. Calm wording works better |
| Format | Structured outputs: `output_config.format` with `type: json_schema`. The answer can start with a thinking block, so pick the text block by type and not by position. Sonnet 5.6 follows formatting rules very closely, so remove rules you do not mean |
| Length | Opus 5.6 is brief by default. For a strict maximum, name about 70% of it |
| Self-check | "Check your answer against these criteria" helps many models. On Opus 5 it causes over-checking, so leave it out there |
| Haiku 5.5 | "Answer directly" does not switch thinking off. Use the setting. Raise the effort to `high` if it misses strict rules. Say that the system rules hold for the whole conversation. Do not place user text inside tool results |
| Caching | See `optimization-and-versioning.md` |

Anthropic's own advice for Opus 5.6 fits every model: a prompt is not a guarantee, so rules that must always hold are also enforced in the application.

## OpenAI GPT

Current pages name GPT-6.3 Astra, GPT-6.2, GPT-6.1 and GPT-6 in several sizes.

| Topic | What to know |
| --- | --- |
| Roles | `developer` message for your rules, `user` for input. Recommended order: identity, instructions, examples, context |
| Caching trap | From GPT-6.2 on, the top-level `instructions` field is placed after the input. Reusable rules belong in a first `developer` message |
| Structure | Markdown for sections, XML for data |
| Thinking | Reasoning models want goals and criteria, like an experienced colleague. Models without reasoning want exact steps. `reasoning.effort` runs from low to max, `none` exists only on some models |
| GPT-6.3 | Start with your existing prompt. Remove broad style rules one at a time. State audience, purpose and how to verify |
| Format | Structured Outputs: a strict `json_schema`, in `response_format` (Chat Completions) or `text.format` (Responses) |
| Stability | Pin a dated model snapshot and keep tests |
| Fine-tuning | Self-serve fine-tuning is closed for new users, and new jobs ended in December 2026 |

## Google Gemini

Names change quickly (Gemini 3 family with 3.x versions). Read the current list.

| Topic | What to know |
| --- | --- |
| Examples | Google recommends examples in every prompt. Few, varied, with identical formatting. Too many are imitated too closely |
| Order | Role, key limits and format at the beginning or in the system instruction. Long material first, question last, with a phrase such as "Based on the information above" |
| Structure | One style of separator, tags or Markdown |
| Thinking | `thinking_level`, high by default on Gemini 3. Do not ask for reasoning steps |
| Temperature | Leave it at 1.0 on Gemini 3. Lower values can cause loops and weaker answers |
| Length | Brief by default. Ask if you want a conversational or detailed answer |
| Format | `responseMimeType: application/json` with `responseJsonSchema`. Code execution for calculations |

## Open-weight models

Llama, Qwen, Mistral, Gemma, DeepSeek and others, run with Ollama, vLLM, LM Studio or a hosting service.

- Use the chat template of the model. A wrong template looks like a stupid model.
- Smaller models need shorter prompts, one task per call, plain wording, more examples and an enforced format.
- Check the context setting of the server. Many start with a small window and silently cut the beginning.
- **vLLM:** `response_format` with a JSON schema, or `structured_outputs` with json, choice, regex or grammar. The older `guided_…` names were replaced.
- **Ollama:** a JSON schema in `format`. Describe the shape in the prompt as well, and use a low temperature for extraction.
- Attack resistance varies widely. Test it yourself, and rely on the application even more.
- Note the exact file, quantization and server version with every result.

## Any other model

Find out six things before you write: roles, context size, how thinking is controlled, how a format is enforced, whether caching exists, and what the provider advises about examples. Then run five test cases before you polish anything.

## Moving a prompt to another model

1. Run it unchanged on the full test set.
2. Translate the technical parts: roles, schema feature, thinking setting, caching layout, tools.
3. Remove what was only there for the old model.
4. Repair failed cases, one change at a time.
5. Compare score, tokens, time and cost, then log it as a new version. It is a new pair, also if the text did not change.

## Sources

- Anthropic: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices with the pages for Opus 5.6, Sonnet 5.6 and Haiku 5.5, and https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- OpenAI, developers.openai.com: Prompt engineering, Prompt guidance for GPT-6.3, Prompt caching, Structured Outputs, Fine-tuning
- Google, ai.google.dev: Prompt design strategies, Gemini 3 guide, model list
- vLLM and Ollama documentation: structured outputs
- OWASP: https://genai.owasp.org/llm2026/llm012026-prompt-injection/
