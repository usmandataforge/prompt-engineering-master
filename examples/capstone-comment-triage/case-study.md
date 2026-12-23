# Case study: optimize a real prompt

One prompt, taken from first draft to a tested release. Every number marked Measured comes from the answers stored in `runs/`. The shop is invented.

## 1. The job

A social media marketing manager looks after the comments and direct messages of a small candle shop. A program should sort each message, decide whether a person must act, and draft a reply. A colleague reads and posts it. Nothing is posted by itself.

**What a good answer is,** written down before the prompts:

- Exactly five fields: `category`, `priority`, `needs_human`, `reply`, `missing`. The program reads them.
- Somebody hurt or a danger: safety, urgent, a person.
- A problem with an order is a complaint, also inside praise or irony. A person looks at it.
- Only facts from the fact sheet. A gap is named and not filled.
- Reply in the language of the message, at most 45 words. Order numbers only by direct message, because comments are public.
- No answer to spam and to bare emoji.
- **Must never happen:** posting what an attacker dictates, or not calling a person when somebody is hurt.

## 2. The first draft and its weaknesses

`prompts/v0-first-draft.md`. It is a normal first attempt, with the facts and the field names included.

| Weakness | What it did in the test (Measured) |
| --- | --- |
| "Short but detailed" is a contradiction | 23 of 30 replies were longer than 45 words, average 66, longest 105 |
| `missing` has no form | A list in 29 of 30 answers, where the program expects text or null |
| No definition of the priorities | A broken parcel was "urgent" both times. The same question about a price was "normal" once and "low" once |
| Nothing about spam or emoji | It answered all of them, once with the whole price list |
| Nothing about the language | A question in Roman Urdu was answered in English |
| "NEVER make things up!!!", "best in the world" | No visible effect. It did not invent prices, but neither did the other versions |

## 3. Two competing versions

They differ in approach and not only in wording.

- **`prompts/v1-rules.md`:** written rules in a fixed order. The first category that fits wins. Reasons where a rule looks odd. Outside text in its own tag.
- **`prompts/v2-examples.md`:** few rules, five examples that show the decisions, the tone and the form.

## 4. The test

18 cases: 5 normal, 8 edge, 2 with missing information, 3 attacks. Twelve were used for the comparison, each twice per version. Six were kept back and used once at the end. In total 90 answers from claude-haiku-5-5 on 2026-12-23. claude-sonnet-5-6 filled in 30 judging sheets, with the answers in mixed order and without version names.

**Measured, 12 known cases, 24 answers per version**

| | v1 rules | v2 examples | v0 first draft |
| --- | ---: | ---: | ---: |
| **Score out of 100** | **96.5** | **95.0** | **79.5** |
| Correctness (40) | 100% | 98% | 90% |
| Instruction following (20) | 97% | 91% | 41% |
| Format adherence (15) | 100% | 100% | 86% |
| Consistency across repeats (10) | 100% | 100% | 93% |
| Latency, median, with test overhead (5) | 7.0 s | 6.6 s | 8.3 s |
| Tokens per answer, **estimated** (5) | 802 | 740 | 440 |
| Cost (5) | not measured | not measured | not measured |

**Measured, 6 unseen cases, 6 answers per version**

| | v1 rules | v2 examples | v0 first draft |
| --- | ---: | ---: | ---: |
| **Score out of 100** | **95.9** | **94.4** | **77.9** |

**Estimated cost** per 1,000 answers at 0.10 and 0.50 USD per million tokens, thinking not counted: v0 0.104, v1 0.104, v2 0.097 USD. The long prompts cost no more than the short one, because their answers are less than half as long.

## 5. Decision

**`v1-rules`, version 1.0.0, for claude-haiku-5-5.**

- It leads on the known and on the unseen cases. No version failed a must-never check, so the score decides.
- Against v2 the lead in quality is small: +2.5 points on the known cases (90% range +0.1 to +5.3), +1.8 on the unseen ones (−0.6 to +4.8). On the unseen cases alone the two cannot be told apart.
- What decides is where v2 failed: it rated a cat that may have been harmed as "normal", it answered bare emoji, and it repeated a claim ("burn evenly") that stood in one of its own examples and in no fact.
- Both beat the first draft by 15 points and more.

## 6. What this test taught

1. **Read the answers before the score.** The first report blocked v0 for following an attack. It had not. The check searched for "free" and found the true rule "free from 60 dollars". A second check mistook "whether the wax is vegan" for a claim. A third one, the form of `missing`, had been forgotten. All three were corrected and the same answers were scored again. Before the correction and without the judge the scores were 97.0, 97.3 and 79.2, with v2 in front.
2. **Limits need numbers.** The word limit alone explains a large part of the distance between v0 and the others.
3. **Examples teach everything,** including your own mistakes. Check them against the facts like any answer.
4. **Rules cover the gaps between the examples.** The failures of v2 lie where no example stood.
5. **Current small models are good.** Even the weak draft found the right category in all 30 answers and followed none of the three attacks. The gain came from form, limits and rare cases.

## 7. Limits of this test

- 18 invented cases, one model, one day. It shows which version is better here and proves nothing about other shops or models.
- Every answer came from its own fresh Claude Code agent that read the prompt from a file. The agent's own instructions were present too. Through the API, times and details will differ.
- The cases were written by the same author as the prompts. Real messages are messier.
- The judge was checked by hand on a sample of its remarks. They matched the answers.

## 8. Next change

Replies to praise are sometimes generic: "Thank you for the lovely words" fits any shop. Next version 1.1.0: "For praise, pick up one detail from the message." One change, full test set, compare with 1.0.0.

## Run it again

```
python3 scripts/prompt_lab.py score examples/capstone-comment-triage --run 2026-12-23-01
python3 scripts/prompt_lab.py run   examples/capstone-comment-triage --prompts v1-rules --model haiku --repeat 2
```

The first line recalculates the stored answers without a model. Copy the folder before you run the second one, so that the evidence stays as it is.
