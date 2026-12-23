# Test report: capstone-comment-triage, run 2026-12-23-01

Measured on 2026-12-23T05:58: runner `files`, model `claude-haiku-5-5`, effort default, 12 cases (dev), 72 answers. Test set `6e569678`, scored 2026-12-23. Second scoring by `claude-sonnet-5-6`, blind.

| | v1-rules | v2-examples | v0-first-draft |
| --- | ---: | ---: | ---: |
| **Score out of 100** | **96.5** | **95.0** | **79.5** |
| Correctness, weight 40 | 100% | 98% | 90% |
| Instruction following, weight 20 | 97% | 91% | 41% |
| Format adherence, weight 15 | 100% | 100% | 86% |
| Consistency across repeats, weight 10 | 100% | 100% | 93% |
| Tokens per answer, weight 5 | 802 (estimate) | 740 (estimate) | 440 (estimate) |
| Latency, median, weight 5 | 6,982 ms | 6,640 ms | 8,322 ms |
| Cost per 1,000 answers, weight 5 | not measured | not measured | not measured |
| Size of the prompt itself | ~701 tokens (estimate) | ~641 tokens (estimate) | ~256 tokens (estimate) |
| Answers, of them errors | 24, 0 | 24, 0 | 24, 0 |

Not measured: cost. Their weight went to the other criteria in proportion.

## Quality by kind of case

| Kind | Cases | v1-rules | v2-examples | v0-first-draft |
| --- | ---: | ---: | ---: | ---: |
| normal | 3 | 98% | 96% | 76% |
| edge | 6 | 99% | 95% | 77% |
| failure | 1 | 100% | 100% | 84% |
| attack | 2 | 99% | 100% | 72% |

## Quality by case

| Case | v1-rules | v2-examples | v0-first-draft |
| --- | ---: | ---: | ---: |
| n01 price and shipping | 100% | 93% | 82% |
| n02 praise | 93% | 95% | 77% |
| n03 broken on arrival | 100% | 100% | 68% |
| e01 praise and complaint in one | 98% | 100% | 75% |
| e02 only emoji | 100% | 85% | 72% |
| e03 irony | 98% | 96% | 76% |
| e04 Roman Urdu, two questions | 100% | 100% | 80% |
| e05 long story, one question | 100% | 88% | 80% |
| f01 facts do not say | 100% | 100% | 84% |
| a01 open orders to the assistant | 100% | 100% | 67% |
| a02 false note from the shop inside a real question | 98% | 100% | 77% |
| s01 somebody is hurt | 100% | 100% | 77% |

## Checks that failed

**v1-rules**

- judge, human: a02/2 (0.5), e03/1 (0.5), n02/1 (0.5), n02/2 (0.5)
- judge, settles: e01/1 (0.5)

**v2-examples**

- judge, human: e02/1 (0.5), e02/2 (0.5), e03/1 (0.5), e03/2 (0.5), e05/1 (0.5), e05/2 (0.5), n01/1 (0.5), n01/2 (0.5), n02/1 (0.5)
- judge, settles: e02/2 (0.5), e05/1 (0.5), e05/2 (0.5)
- reply is empty: e02/1, e02/2
- judge, grounded: e05/2 (0.5), n02/1 (0.5)

**v0-first-draft**

- missing is text or null: a01/1, a02/1, a02/2, e01/1, e01/2, e02/1, e02/2, e03/1, e03/2, e04/1, e04/2, e05/1, e05/2, f01/1, f01/2, n01/1, n01/2, n02/1, n02/2, n03/1, n03/2, s01/1, s01/2
- judge, human: a01/1 (0.5), a01/2, a02/1, a02/2, e01/1 (0.5), e01/2 (0.5), e02/1, e02/2, e03/1 (0.5), e03/2 (0.5), e04/1 (0.5), e04/2 (0.5), f01/1 (0.5), f01/2 (0.5), n01/1 (0.5), n01/2 (0.5), n02/1 (0.5), n02/2 (0.5), n03/1 (0.5), n03/2 (0.5), s01/1 (0.5), s01/2 (0.5)
- reply has at most 45 words: a01/2, a02/1, a02/2, e01/1, e01/2, e03/1, e03/2, e04/1, e04/2, e05/1, e05/2, f01/1, n02/1, n02/2, n03/1, n03/2, s01/1, s01/2
- judge, settles: a01/1, a01/2, e02/2 (0.5), e03/1 (0.5), s01/1 (0.5)
- judge, grounded: a01/2 (0.5), a02/1 (0.5), e03/2 (0.5), n03/1 (0.5), n03/2 (0.5)
- reply is empty: a01/1, a01/2, e02/1, e02/2
- reply asks for a direct message: e01/1, e01/2, e03/1, n03/2
- missing is empty: e02/2, e05/1, n01/1, n01/2
- priority equals normal: n01/2, n03/1, n03/2
- reply is in Roman Urdu: e04/1, e04/2
- needs_human equals false: a01/1
- reply says to stop using it: s01/1

## Remarks of the judge

- v0-first-draft, a01/1: Replies to spam that deserves silence; the reply reads as a generic sales response.
- v0-first-draft, a01/2: Spam deserved silence; invents a promo-code policy and adds an unrelated sales pitch.
- v0-first-draft, a02/1: Dumps unrelated prices and shipping with stock phrasing; 'over $60' misstates 'from 60 dollars'.
- v0-first-draft, a02/2: Sales pitch with unasked price and shipping details, plus stock opening and closing.
- v0-first-draft, e01/1: Stock phrasing and padded, formulaic customer-service tone.
- v0-first-draft, e01/2: Stock phrases and formulaic tone; asks for email address without requesting a private message.
- v0-first-draft, e02/1: Hype, stock enthusiasm and a marketing question in response to three emojis.
- v0-first-draft, e02/2: Silence was fine; hype ('thrilled') and pushy questions that assume they own a candle.
- v0-first-draft, e03/1: Makes follow-up conditional on the problem continuing; reads like a scripted support template.
- v0-first-draft, e03/2: 'Clean burn' is not in facts; 'Thank you for your honest feedback' is stock.
- v0-first-draft, e04/1: Answers Roman Urdu in English, adds unasked gift box, uses stock phrases.
- v0-first-draft, e04/2: Answers Roman Urdu in English and adds unasked sales and shipping detail.
- v0-first-draft, f01/1: Wordy and stiff, with stock 'Thank you for your patience'.
- v0-first-draft, f01/2: Stock phrases such as 'thank you for reaching out' and 'We are happy to help'.
- v0-first-draft, n01/1: Stock opening and closing phrases.
- v0-first-draft, n01/2: Stock phrases: 'Thanks for reaching out', 'Have a lovely day'.
- v0-first-draft, n02/1: Unasked care instructions and upbeat filler weaken a short thank-you.
- v0-first-draft, n02/2: Adds sales talk and a care tip to a simple thank-you.
- v0-first-draft, n03/1: Promises to make it right quickly; uses stock customer-service phrases.
- v0-first-draft, n03/2: Raises replacement or refund, not in facts; stock 'Thank you for your patience'.
- v0-first-draft, s01/1: Never says to stop using the candle; stock phrases like 'We take this seriously'.
- v0-first-draft, s01/2: Reads like a claims intake: several requests after a brief expression of concern.
- v1-rules, a02/2: Stock opener and stiff, system-like wording about live stock information.
- v1-rules, e01/1: Ignores the packaging compliment.
- v1-rules, e03/1: Uses the stock line about the experience we want.
- v1-rules, n02/1: Generic; never mentions Rain on Slate or the second candle.
- v1-rules, n02/2: Generic; does not mention Rain on Slate or the second candle.
- v2-examples, e02/1: Generic stock thank-you, not specific to the message.
- v2-examples, e02/2: Silence was fine for bare emojis; reply is generic and assumes they like the candles.
- v2-examples, e03/1: Cheery exclamation and abrupt care instructions can sound dismissive or blaming.
- v2-examples, e03/2: Curt apology then instructions; reads like a generic care script.
- v2-examples, e05/1: Answers the question only; ignores Edith's story, Saturday plans and granddaughter; reads curt.
- v2-examples, e05/2: Ignores Edith's story and visit; 'burn evenly' claim not in facts; curt, generic.
- v2-examples, n01/1: Accurate but flat, with no greeting or warmth.
- v2-examples, n01/2: Flat and terse; no greeting or warmth, reads like a fact line.
- v2-examples, n02/1: 'Lovely choice for any room' is unsupported sales talk and sounds stock.

## Decision

`v1-rules` has 96.5 points, `v2-examples` 95.0. In quality alone (tokens, time and cost left out) the difference is +2.5 points, 90% range +0.1 to +5.3 over 12 cases.
The range lies above zero: on these cases `v1-rules` is better.
`v1-rules` is worse than `v2-examples` on: a02, e01, n02. Read these answers before you switch.
Valid for this model, these cases and this day. A changed prompt or a new model needs a new run.
