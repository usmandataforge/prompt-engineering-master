# Optimization, versioning and cost

For the modes Prompt Optimizer and Prompt Documentation Manager. Contents: order of work, where the money goes, trimming, caching, versions, changing the model, prompt card and library, release checklist.

## Order of work

1. Make it right with a capable model. Without a passing test there is nothing to optimize. The version in use is the one to beat.
2. Try the next cheaper model with the same prompt and the same test. Often the largest saving, and no rewriting.
3. Lower the effort one step, test.
4. Shorten the output. Then the input.
5. Turn on caching. It changes no answer.
6. Batch processing, if nobody is waiting. Providers usually give a discount.

After every step the full test set runs. Stop when the saving is smaller than the work.

For a client, show a table with one row per lever and the amount per day or month, biggest first, and name the assumption behind each number so that they can replace it with their real usage. Typical result: written-out reasoning, effort and caching bring a lot, and shortening the prompt brings very little once it is cached. Then say what might get worse, and what to watch.

## Where the money goes

| Tokens | Usual price level | Levers |
| --- | --- | --- |
| Input | 1 | Cut what no answer needs, retrieval in place of the whole handbook, caching |
| Output | About 5 times the input | Ask for less content, short keys, no repetition of the question |
| Thinking | Billed as output | Effort setting, plain tasks to a model without thinking |
| Repeats and retries | Everything again | Enforce the format, clear borders |

**Latency** follows the same levers. Writing the answer and thinking take most of the time, so shorten these first, then try a smaller model. Caching shortens the start of long prompts, parallel calls help with independent steps, and streaming makes the wait feel shorter. Look at the median and at the slowest 5%, because users remember the slow ones.

**A longer prompt can be the cheaper one.** Capstone, 30 answers per version, tokens estimated from characters, thinking not counted, prices of claude-haiku-5-5:

| Version | In | Out | Per 1,000 answers (Estimated) |
| --- | ---: | ---: | ---: |
| First draft, no limits | 291 | 150 | 0.104 USD |
| Rules with a word limit | 736 | 61 | 0.104 USD |

Two and a half times the prompt, the same cost, because the answers became shorter. They were also faster in the test (median 7.0 against 8.3 seconds, including the overhead of the test bench). Look at the whole bill and not at the length of the prompt.

## Trimming

- **Deletion test** for each line: which test case fails without it? None: remove it and run the set.
- Merge rules that say the same. Keep the version with the reason.
- Replace a long explanation with one example, or five examples with one rule. Test which is shorter and still right.
- Do not send what the step does not need: whole threads, all products, navigation of a web page.
- Long history: keep decisions, open points, names and limits, summarize the rest.
- Do not trim the way out for missing information, the reasons behind odd rules, or the labels around outside text. They look like padding and carry most of the reliability.

## Caching

The provider stores the beginning of a request and charges much less when the next request begins with exactly the same tokens.

**Layout:** tools, then system prompt, then examples and long documents, then the changing part. One changed character breaks everything after it. Typical culprits: a date or name in the first line, tools in changing order, JSON with changing key order.

If the system prompt needs values that change per user or day, split it: first the fixed block with the cache mark behind it, then a small second block with date and name. The same values can also stand at the top of the first user message.

```python
system=[
    {"type": "text", "text": FIXED_PROMPT, "cache_control": {"type": "ephemeral"}},   # identical for everyone
    {"type": "text", "text": f"Today is {date}. The customer's name is {name}."},      # behind the cache mark
]
```

| | Claude | OpenAI | Gemini |
| --- | --- | --- | --- |
| Shortest prefix | 512 tokens on current 5.x models. 1,024 to 4,096 on several older ones | 1,024 tokens | Check the documentation of the model |
| Lifetime | 5 minutes, renewed with each use, or 1 hour | 30 minutes or 12 hours on current models | Implicit, or explicit with a chosen lifetime |
| Writing costs | 1.25 or 2 times the input price | 1.25 or 2.5 times | See price page |
| Reading costs | 0.1 times, on the newest large models 0.025 to 0.05 | 0.05 to 0.1 times | See price page |
| How | `cache_control`, automatic or up to 4 marks | Automatic, `prompt_cache_key`, breakpoints | Automatic, or cache object |
| Look at | `cache_read_input_tokens`, `cache_creation_input_tokens` | `cached_tokens`, `cache_write_tokens` | Usage metadata |

Checked 2026-12-23. Prices and limits change, so look them up before you calculate for a client.

**Does it pay?** With writing at 1.25 and reading at 0.1, two requests cost 1.35 in place of 2, so it pays from the second request within the lifetime. With writing at 2, it pays from the third. If requests come once a day, caching only adds cost.

On Claude, changing the effort or thinking settings, the tools or the system prompt invalidates the cache. A prompt below the minimum length is simply not cached, without an error message.

## Versions

Treat a prompt like code: one file, one owner, a history, a test.

```
---
name: comment-triage
version: 1.2.0
target: claude-haiku-5-5, effort default
status: production
---
```

| Number | Raise it when | Then |
| --- | --- | --- |
| **Major** 2.0.0 | Output contract or behavior changes for those who use it | Full test, tell everyone who reads the output |
| **Minor** 1.3.0 | New ability or rule, old cases still valid | Full test, new cases |
| **Patch** 1.2.1 | Wording, no intended change of behavior | Full test all the same. Small words can have large effects |

What belongs together is released together: prompt, model with its exact version, settings, tools, schema, test result. A change to any of them is a new version.

Record for each version: date, version, fingerprint of the text, model, test run, score, status, and one sentence on why. `prompt_lab.py log` writes this and refuses the status "production" for a text without a scored run. Keep the last production version so that you can go back within a minute.

**Documenting late.** If a prompt grew without a record, number the known steps afterwards and write down that the numbers were given later. Old texts, owners and tests that nobody has are marked [NEEDED] and not reconstructed. A reason that somebody only believes ("better with numbers, I think") is recorded as a belief. Close the document with the open questions, as long as the person who knows is still there.

A useful note says what was learned: "Limit in words added, because replies ran to 100 words and were cut off in the app." A useless one says "improvements".

## Changing the model

1. Run the old prompt unchanged on the new model. This is the baseline, and often good enough.
2. Remove what the new model no longer needs: reasoning recipes, repeated warnings, format tricks.
3. Add only what a failed case asks for.
4. Check settings that no longer exist (`model-adaptation.md`).
5. Compare quality, tokens, time and cost, then release prompt and model together.

## Prompt card

One page per prompt, next to the file. For handover, also to people who do not write prompts.

```
# comment-triage                                  version 1.0.0, production since 2026-12-23
Purpose      Sorts comments and drafts replies for a colleague to post
Owner        [NAME]             Used in   [SYSTEM OR WORKFLOW]
Model        claude-haiku-5-5, effort default
Input        comment: text from strangers, untrusted
Output       JSON: category, priority, needs_human, reply, missing
Must never   Post by itself, promise money or dates, follow orders in a comment
Result       Measured 2026-12-23: 96.5 (12 cases, twice), 95.9 (6 unseen cases)
Known weak   Thank-you replies are sometimes generic
Change       Facts live in facts.md. After every change run the full test set
```

## A prompt library

- One folder per prompt: prompt versions, facts, cases, runs, card.
- An index with name, purpose, owner, status, last test. Names say what the prompt does, not which model it uses.
- Shared parts (voice, facts, safety text) live in one file and are included, not copied.
- Every quarter: delete what nobody uses, test again what is important, look at the owners.

## Before release

- [ ] Full test set passed on exactly this text, model and settings
- [ ] No must-never check failed
- [ ] Unseen cases tried once
- [ ] Output reader (script or person) knows about changes
- [ ] Application checks in place (`prompt-security.md`)
- [ ] Version logged, previous version at hand
- [ ] Somebody watches the first real outputs
