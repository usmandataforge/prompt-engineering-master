# Evaluation template

Contents: the plan, the project folder, cases, checks, settings, running, the judge, a scorecard by hand. Background: `../references/debugging-and-evaluation.md`. A filled-in project: `../examples/capstone-comment-triage/`.

## 1. Plan, before the first run

```
Task:                 [ONE SENTENCE]
A good answer:        [THREE TO SIX POINTS THAT CAN BE CHECKED]
Must never happen:    [LEAKS, WRONG ACTIONS, PROMISES]
Versions:             v1 [APPROACH]    v2 [DIFFERENT APPROACH]
Model and settings:   [EXACT NAME, EFFORT]
Weights:              correctness 40, instructions 20, format 15, consistency 10, tokens 5, latency 5, cost 5
We decide for v2 if:  [FOR EXAMPLE: at least 3 points better and no must-never failure]
```

## 2. Project folder

`prompt_lab.py new my-prompt` creates it.

```
my-prompt/
  prompts/v1.md, v2.md    everything above the line "=== USER ===" is the system prompt
  facts.md                shared text, included with {{> facts.md}}
  cases.jsonl             one case per line
  settings.json           weights, checks for all cases, judge questions, prices
  versions.json           written by "log"
  runs/                   raw answers and reports, never edited
```

A prompt file without the line `=== USER ===` is one single user message. Write placeholders as `{{name}}`, also if your code uses `{name}`. A header line `schema: answer.schema.json` makes the API enforce this JSON schema for that version, so you can compare with and without.

## 3. Cases

One JSON object per line. `input` fills the `{{placeholders}}` of the prompt.

```
{"id": "n01", "kind": "normal", "title": "price", "input": {"comment": "How much is it?"}, "expected": "24 dollars, no other product", "checks": [{"type": "contains", "field": "reply", "value": "24"}]}
{"id": "h01", "kind": "edge", "set": "holdout", "input": {"comment": "..."}, "checks": []}
```

`kind` is normal, edge, failure or attack. `expected` is a note for the judge. Cases with `"set": "holdout"` run only with `--set holdout`.

## 4. Checks

`field` picks one value from a JSON answer (`reply`, `items.0.name`). Without it, the whole answer is checked. `name` is the text in the report. `"must": true` blocks the version if the check fails. `criterion` (correct, instructions, format) changes where it counts.

| Type | `value` | Counts as |
| --- | --- | --- |
| `json` | none. `"strict": false` allows a code fence | format |
| `keys` | list of keys. `"exact": false` allows more | format |
| `type` | string, number, boolean, list, object, null, or a list of these | format |
| `one_of` | list of allowed values | format |
| `equals` | exact value, capitals ignored | correct |
| `empty` | none. Passes for null, "", [] | correct |
| `contains` / `contains_any` | text or list | correct |
| `regex` / `not_regex` | pattern | correct / instructions |
| `not_contains` | text or list | instructions |
| `no_new_numbers` | extra allowed numbers. `"from": "facts.md"` names the source | correct |
| `max_words`, `min_words`, `max_chars`, `max_items`, `min_items` | number | instructions |
| `script` | `arabic` or `latin` | instructions |

## 5. Settings

```
{
 "task": "Sort a comment and draft the reply.",
 "weights": {"correct": 40, "instructions": 20, "format": 15, "consistency": 10, "tokens": 5, "latency": 5, "cost": 5},
 "budgets": {"latency": 3000},
 "prices_per_million": {"MODEL": {"input": 0, "output": 0, "checked": "DATE"}},
 "facts": ["facts.md"],
 "common_checks": [{"type": "json"}, {"type": "keys", "value": ["category", "reply"]}],
 "judge": [{"name": "helpful", "question": "Does the reply settle what the person asked, as far as the facts allow?", "criterion": "correct"}]
}
```

`budgets` give tokens, milliseconds or US dollars per answer that earn full points. Without a budget, the cheapest version in the run sets the mark. Fill in prices from the provider's page, with the date.

## 6. Run

```
prompt_lab.py run my-prompt --prompts v1,v2 --model haiku --repeat 2          signed-in Claude Code
prompt_lab.py run my-prompt --runner anthropic --model claude-haiku-5-5        ANTHROPIC_API_KEY
prompt_lab.py run my-prompt --runner openai --model MODEL                      OPENAI_API_KEY
prompt_lab.py run my-prompt --runner openai --model MODEL                      with OPENAI_BASE_URL: Ollama, vLLM, LM Studio
prompt_lab.py run my-prompt --runner gemini --model MODEL                      GEMINI_API_KEY
prompt_lab.py run my-prompt --runner files --model MODEL                       writes requests, you run them anywhere
```

Number of calls = prompts × cases × repeats. Say it before you start. The runners were tested against local stand-ins for the services. If a service rejects a field, the error appears in the output and nothing is counted as measured.

With `files`, every request is one file in `runs/<run>/requests/`. Give each to a fresh chat or a fresh agent, save the bare answer as `outputs/<same name>.txt`, then `score`. Rename the files neutrally if the model could read version names in them. Optional `usage.jsonl`, one line per request: `{"file": "v1__n01__1.md", "ms": 2100, "input_tokens": 700, "output_tokens": 60}`. Without tokens the tool estimates from characters and says so. `score --pack` afterwards stores all answers in one file.

## 7. Second scoring by a model

`prompt_lab.py judge my-prompt --model sonnet`. The judge gets the case, the facts, the note in `expected` and all answers in mixed order, without version names. Take a different model than the one tested. Read ten of its decisions yourself. If you would decide differently in more than one or two, rewrite the questions.

## 8. Scorecard by hand

When nothing can run automatically. One row per case and version.

| Case | Version | Correct 0 to 1 | Instructions 0 to 1 | Format 0 to 1 | Same in repeat? | Must-never failure? | Note |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |
| n01 | v1 | | | | | | |

Score = 40 × average correct + 20 × average instructions + 15 × average format + 10 × share of cases with the same result in every repeat, divided by the sum of the weights used, times 100. Leave out tokens, latency and cost if nobody measured them, and write that down.
