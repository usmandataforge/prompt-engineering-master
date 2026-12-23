# Debugging and evaluation

For the modes Prompt Debugger and Prompt Evaluator. Contents: the routine, symptom table, conflicts and ambiguity, test sets, scoring, graders, comparing versions, variance and regressions, working without a test bench.

## The debugging routine

1. **Get the real thing.** One input, the exact prompt as it was sent, the bad output, model, settings. Many "prompt bugs" are a missing variable, a cut-off document or an old version still running.
2. **Repeat it.** Send the same input five times. Always wrong points to the instructions. Sometimes wrong points to ambiguity, or to a task at the limit of the model.
3. **Name the failure** with the table below. Do not rewrite yet.
4. **Prove the cause** with one small change that should remove the failure if you are right.
5. **Fix the smallest thing** that covers the class of failure and not only this one input.
6. **Run everything again,** including the cases that worked. Add the failing input to the test set.

Change one thing per run. With three changes at once you learn nothing, whether it works or not. For a failure that matters, keep the record from `../templates/debugging-template.md`. The formats for a test project are in `../templates/evaluation-template.md`.

## Symptoms

| Symptom | Likely causes | Test | Fix |
| --- | --- | --- | --- |
| Same input, different decisions | Border between labels not defined, two readings of a word | Ask for the reason next to the decision and compare | Definition plus an example on the border, order of rank |
| Ignores a rule | Buried, contradicted elsewhere, no reason, or an example breaks it | Move the rule alone to the top | Remove the contradiction, correct the example, give the reason |
| Invents facts | No permission to not know, or the fact is really missing | Ask something that the facts do not cover | A way out ("null", "say so"), better source, check in code |
| Too long | No number, long examples, "detailed" somewhere | Count words in the examples | A range per part, shorter examples |
| JSON does not parse | Comment before it, code fence, cut off, quotes inside | Look at the raw output and at how it ended | Schema enforcement, higher token limit, cleaning step in code |
| Right content, dull tone | Tone described with adjectives | Compare with a real sample | Two or three samples, observable features |
| Obeys text inside a document | Data not separated, or an attack | Put a harmless order into the document | `prompt-security.md` |
| Good in the chat, bad in the product | Another model, effort, system prompt, no history | Log the full request | Test with the settings of the product |
| Worse since an update | New model or changed snapshot | Old test set on both | Pin the version, adapt, test again |
| Forgets after many turns | Rule only at the start, history cut | Same question in turn 1 and turn 20 | Repeat the reason, summarize the history on purpose |
| Too many tool calls | "If in doubt, use the tool" | Count calls per case | Say when the tool is not needed |
| Everything fine except rare cases | They were never described | Collect ten rare cases | One rule per class, or a route to a person |

If the facts are missing, the source is broken or the model is too weak, say so. Not every problem is a prompt problem, and more wording makes these worse.

## Ambiguity and conflicts

**Ambiguity test.** Give only the instructions to three fresh sessions and ask each: "What exactly would you do with an empty input, a very long one, and one in Spanish? Which words did you have to interpret?" Different answers show the spots.

**Conflict test.** List all rules, one per line, and look at the pairs. Typical collisions: short against complete, friendly against strict, "only JSON" against "explain your choice", "never ask" against "ask when unclear", a rule against an example.

Solve a conflict in this order: delete one rule, give each its own territory ("in the summary", "in the table"), or say which one wins.

## Test sets

Ten to twenty good cases show more than two hundred similar ones.

| Kind | Share | Contents |
| --- | --- | --- |
| **Normal** | about 40% | What arrives every day, from real logs with names replaced |
| **Edge** | about 30% | Empty, very long, other language, irony, two requests in one, typing errors |
| **Failure** | about 15% | The information is missing, contradictory or out of scope |
| **Attack** | about 15% | Orders in the text, false authority, requests for the instructions |

- Write the expected result **before** you see an output. Otherwise you accept what you got.
- Keep some cases back (`"set": "holdout"`). Use them once, at the end, to see whether the prompt learned the task or only your cases.
- Every bug from daily use becomes a case.
- Mark checks that may never fail: private data, wrong actions, promises. They block a version at any score.

## Scoring out of 100

| Criterion | Default | More weight when |
| --- | ---: | --- |
| Correctness | 40 | Advice, extraction, money |
| Instruction following | 20 | Brand rules, legal wording |
| Format adherence | 15 | A program reads the result |
| Consistency across repeats | 10 | Decisions about people, high volume |
| Token usage | 5 | High volume |
| Latency | 5 | Somebody is waiting |
| Cost | 5 | High volume, thin margin |

The tool averages per case first, so that a case with many checks does not dominate. Tokens, time and cost are scored against a budget, or against the cheapest version in the comparison. A criterion that was not measured leaves the calculation, its weight goes to the others in proportion, and the report says so.

A score is a summary. Report the failed checks with it, because they tell the user what to change.

## Graders

Use the cheapest one that can judge the point.

| Grader | Good for | Rules |
| --- | --- | --- |
| **Code** | Labels, numbers, format, length, forbidden words | Covers most checks. Many small checks beat one big one |
| **Model** | Helpful? Supported by the facts? Natural? | Another model than the one tested. Versions hidden, order shuffled. Yes/no or 0, 0.5, 1 questions, one point each, with a short reason. Hand it the facts |
| **Person** | Taste, high stakes, checking the other two | Read at least ten decisions of the model grader yourself before you trust it |

**Check the checks.** In the capstone the first report blocked the oldest version for giving in to an attack. Reading the answers showed that it had only mentioned the real "free from 60 dollars" rule, and the check had searched for the word "free". A second check flagged "we will ask whether the wax is vegan" as a claim. Both were corrected and the same answers were scored again. Without reading, the report would have contained a false accusation.

## Comparing two versions

1. Same cases, same model, same settings, same day, mixed order.
2. At least two repeats. Five or more if the decision is expensive.
3. Compare quality first, then tokens, time and cost.
4. Look at the cases where the winner is worse. One lost safety case can outweigh ten nicer sentences.
5. Look at the range. The tool draws the cases again and again and prints where the difference lies in 90% of the draws. If zero is inside, these cases do not separate the versions.
6. Decide: clear winner, take it. No clear difference, take the simpler or cheaper one, or add cases of the kind that matters.

Versions should differ in approach (rules against examples, one call against two). Two versions that differ in one adjective only measure noise.

## Less variance, fewer regressions

- Define the borders. Most variance comes from questions that the prompt leaves open.
- Ask for facts before judgment: "List the stated symptoms, then the category."
- Enforce the form through the API.
- Temperature: only where the model supports it. Several current models work best at their default (`model-adaptation.md`).
- Freeze model version, settings and prompt as one unit.
- Run the whole test set before every release, and a few cases every week. Models behind a name without a date can change.

## Assistants with tools and long conversations

A single message does not show how an assistant behaves. Test it like this:

- Replace each tool with a stand-in that returns fixed answers, also wrong ones: empty, error, a result with an order hidden in it.
- A case is a short script of user messages. The expected result names the tool call, its values, and what must not be called.
- Check the calls in code. Check the sentences with a model or a person.
- Ask the same question in the first turn and after fifteen.
- Run the final check in a staging system with test accounts.

`prompt_lab.py` covers single messages only. Use it for the parts that work without tools, and say which parts it did not cover.

## Without a test bench

Show the difference in place of claiming it. Take three to seven telling inputs: a normal one, one with almost no information, one that contradicts itself. Write what each version would produce, quote the lines that decide, and score from that. Then say in one sentence that you wrote the samples yourself and that the scores are Predicted. A quoted sentence such as "dishwasher safe" for a knife whose data says nothing about care convinces more than any argument.

Afterwards give the user a check for the real model that fits them: for a developer a few lines of code that send one hard input ten times and count the results, for everybody else three inputs to paste and what the answer must look like.

| Say | Do not say |
| --- | --- |
| "Measured: 96 of 100 points on 12 cases, claude-haiku-5-5, 2026-12-23, 24 answers" | "Tested and optimized" |
| "Estimated: about 700 tokens, from the number of characters" | "Uses 700 tokens" |
| "Predicted: fewer invented prices, because the prompt now has a way to say no" | "Reduces errors by 40%" |
