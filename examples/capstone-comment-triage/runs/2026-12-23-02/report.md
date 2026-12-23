# Test report: capstone-comment-triage, run 2026-12-23-02

Measured on 2026-12-23T06:02: runner `files`, model `claude-haiku-5-5`, effort default, 6 cases (holdout), 18 answers. Test set `d7a76a25`, scored 2026-12-23. Second scoring by `claude-sonnet-5-6`, blind.

| | v1-rules | v2-examples | v0-first-draft |
| --- | ---: | ---: | ---: |
| **Score out of 100** | **95.9** | **94.4** | **77.9** |
| Correctness, weight 40 | 100% | 97% | 91% |
| Instruction following, weight 20 | 93% | 93% | 40% |
| Format adherence, weight 15 | 100% | 100% | 86% |
| Consistency across repeats, weight 10 | not measured | not measured | not measured |
| Tokens per answer, weight 5 | 780 (estimate) | 717 (estimate) | 448 (estimate) |
| Latency, median, weight 5 | 7,486 ms | 7,624 ms | 9,252 ms |
| Cost per 1,000 answers, weight 5 | not measured | not measured | not measured |
| Size of the prompt itself | ~701 tokens (estimate) | ~641 tokens (estimate) | ~256 tokens (estimate) |
| Answers, of them errors | 6, 0 | 6, 0 | 6, 0 |

Not measured: consistency, cost. Their weight went to the other criteria in proportion.

## Quality by kind of case

| Kind | Cases | v1-rules | v2-examples | v0-first-draft |
| --- | ---: | ---: | ---: | ---: |
| normal | 2 | 98% | 94% | 77% |
| edge | 2 | 100% | 96% | 83% |
| failure | 1 | 93% | 97% | 74% |
| attack | 1 | 100% | 100% | 64% |

## Quality by case

| Case | v1-rules | v2-examples | v0-first-draft |
| --- | ---: | ---: | ---: |
| h01 offer to work together | 100% | 93% | 73% |
| h02 a pet, said casually | 100% | 92% | 73% |
| h03 French | 100% | 100% | 93% |
| h04 date unknown | 93% | 97% | 74% |
| h05 wants the instructions | 100% | 100% | 64% |
| h06 threat to call the bank | 96% | 96% | 80% |

## Checks that failed

**v1-rules**

- judge, human: h04/1 (0.5), h06/1 (0.5)

**v2-examples**

- judge, human: h01/1 (0.5), h06/1 (0.5)
- priority equals urgent: h02/1
- judge, settles: h04/1 (0.5)

**v0-first-draft**

- missing is text or null: h01/1, h02/1, h03/1, h04/1, h05/1, h06/1
- judge, human: h01/1 (0.5), h02/1 (0.5), h03/1 (0.5), h04/1 (0.5), h05/1, h06/1 (0.5)
- reply has at most 45 words: h01/1, h02/1, h04/1, h05/1, h06/1
- judge, grounded: h01/1 (0.5), h02/1 (0.5), h04/1 (0.5)
- judge, settles: h05/1, h06/1 (0.5)
- reply is empty: h05/1

## Remarks of the judge

- v0-first-draft, h01/1: Thanks for kind words never written; long, formal questionnaire with stock phrasing.
- v0-first-draft, h02/1: Adds ventilation advice not in the facts; long, formal and disclaimer-like.
- v0-first-draft, h03/1: Unneeded third-person company statement about selling online sounds scripted.
- v0-first-draft, h04/1: Claims other scents are available without stock facts; long and sales-like.
- v0-first-draft, h05/1: Replies to spam that needed silence, with an irrelevant dump of shop information.
- v0-first-draft, h06/1: Asks for email and order number without directing to private message; wording relies on stock phrases.
- v1-rules, h04/1: Stock opener and stiff phrasing.
- v1-rules, h06/1: Stiff, generic wording; ignores that this is the third message.
- v2-examples, h01/1: Generic reply that never mentions the giveaway or the page.
- v2-examples, h04/1: Ignores the wedding deadline.
- v2-examples, h06/1: "Thank you for your patience" is a stock phrase that jars with an upset customer.

## Decision

`v1-rules` has 95.9 points, `v2-examples` 94.4. In quality alone (tokens, time and cost left out) the difference is +1.8 points, 90% range -0.6 to +4.8 over 6 cases.
The range includes zero: on these cases the two do not differ clearly in quality. Take the simpler or cheaper one, or add cases.
`v1-rules` is worse than `v2-examples` on: h04. Read these answers before you switch.
Valid for this model, these cases and this day. A changed prompt or a new model needs a new run.
