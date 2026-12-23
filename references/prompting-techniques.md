# Zero-shot, few-shot and beyond

For the mode Few-Shot Designer. Contents: choosing, designing examples, order, rules against examples (measured), few-shot against retrieval and fine-tuning, checklist.

## Choose

Start without examples. Add them when you see a reason in the outputs.

| What you see | Use |
| --- | --- |
| A common task, a clear format, good answers | Zero-shot. Stop here |
| Right content, wrong form or tone, and the form is hard to describe | 3 to 5 examples |
| Labels with fuzzy borders | A definition for each label, plus examples that sit on the borders |
| The model does not know your facts | Context or retrieval. Examples do not teach facts |
| A decision with several conditions | Written rules in a fixed order. Examples alone leave gaps |
| Every input is very different, and hundreds of good examples exist | Pick the 3 to 5 most similar ones per request (dynamic few-shot) |
| Thousands of requests a day, stable task, long example block | Test a smaller model with the same examples, then caching, then fine-tuning |

Model families differ. Google recommends examples in nearly every Gemini prompt. Current Claude and GPT models often do well without them. Check `model-adaptation.md`, then let the test decide.

## Design the set

Write down first what each example has to teach. An example that teaches nothing new is dropped.

| Example | Input type | What it teaches | Label or result |
| --- | --- | --- | --- |
| 1 | Typical | The format and the usual length | question |
| 2 | Mixed signals | Which signal wins | complaint |
| 3 | Rare and important | The one that must never be missed | safety |
| 4 | Information missing | How to say "not known" | question, needs a person |
| 5 | Nothing to do | An empty result is allowed | spam, null |

Rules for a good set:

- **Real inputs.** Take them from logs, with names and numbers replaced. Clean, invented inputs teach a world that does not exist.
- **Different in everything that should not matter** (topic, length, wording) and identical in what should (format, tone, field order). The model copies whatever repeats.
- **Balanced labels.** If four of five examples say "complaint", the model leans to "complaint".
- **At least one empty or "don't know" result,** or the model learns that there is always an answer.
- **Correct to the last word.** Examples outrank rules in practice. In the capstone, the example set contained the phrase "burns evenly to the end", which was nowhere in the facts. One of the test answers then told a customer that the candle would "burn evenly". The blind judge caught it.
- **Not from the test set.** An example that also appears as a test case measures memory. If you have only a few real inputs, keep them for the test and write the examples yourself in the same style.
- **Quote strange output only as a labeled mistake,** together with the corrected version and the reason. Unlabeled bad examples get imitated.

Three to five is the usual range. One or two get copied too closely. Above eight, ask what each one still adds.

## Format

```
<examples>
<example>
<message>Can I send my empty glass back for a refill?</message>
<answer>{"category": "question", "needs_human": true, "missing": "whether refills exist"}</answer>
</example>
...
</examples>
```

Use the same tags for the examples and for the real input. In an API you can also send examples as alternating user and assistant messages. For a prompt that people edit, tags are easier to maintain.

If the model thinks before answering, examples of the result are enough. Do not write reasoning into the examples just to make it think.

## Order

- Do not group by label. Mix them, so that no pattern such as "the last three were all spam" appears.
- The last example has the strongest pull, mainly on small models. Put a typical case there, not the oddest one.
- If two orders give clearly different scores, the examples carry too much weight. Improve the rules or add variety.

## Rules or examples? What one test showed

Capstone, claude-haiku-5-5, 2026-12-23. Same facts and same task, 12 cases twice and 6 unseen cases once per version.

| | Written rules | Five examples, few rules |
| --- | ---: | ---: |
| Score, known cases | 96.5 | 95.0 |
| Score, unseen cases | 95.9 | 94.4 |
| Prompt size (estimate) | 701 tokens | 641 tokens |

The examples were nearly as good and a little shorter. They failed exactly where no example covered the situation: a comment made only of emoji, and a cat that may have been harmed, which was rated "normal" instead of "urgent". On the unseen cases the gap was within the noise. One small test with one model is a hint and not a law.

**Practical rule:** use rules for decisions, examples for form and tone. Combine them when both matter, and make sure they agree.

## Few-shot, retrieval or fine-tuning

| | Few-shot | Retrieval | Fine-tuning |
| --- | --- | --- | --- |
| Solves | Form, tone, border cases | Missing or changing facts | Stable behavior at high volume, shorter prompts, a small model doing one job |
| Needs | 3 to 5 examples | A clean, searchable source | Hundreds or more correct examples, a test set, somebody who maintains it |
| Change takes | Minutes | Minutes, by updating the source | A new training run and a new test |
| Weak at | Facts, very long tails | Style, behavior | Facts that change, tasks that still move |

Order of attempts: better prompt, then examples, then retrieval, then a stronger model, then fine-tuning. Before you recommend fine-tuning, check that it is still offered. OpenAI closed its self-serve fine-tuning to new users in 2026 (checked 2026-12-23). Open-weight models can still be tuned by yourself.

## Checklist

- [ ] The prompt without examples was tried first
- [ ] Each example teaches something of its own
- [ ] Labels are balanced and mixed
- [ ] One example shows missing information or an empty result
- [ ] Every example follows every written rule, including facts and length
- [ ] No example comes from the test set, and no real person can be recognized
