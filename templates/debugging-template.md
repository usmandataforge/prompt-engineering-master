# Debugging template

One record per failure. Background: `../references/debugging-and-evaluation.md`.

```
Failure:        [WHAT HAPPENS, IN ONE SENTENCE]
Expected:       [WHAT SHOULD HAPPEN]
How often:      [X OF Y TRIES WITH THE SAME INPUT]
Since when:     [ALWAYS / SINCE A CHANGE OF PROMPT, MODEL, DATA]
Model, setup:   [NAME, EFFORT, SYSTEM PROMPT VERSION, TOOLS]

Input:
[EXACT TEXT]

Output:
[EXACT TEXT, NOT A SUMMARY]

Class:          [ambiguous rule / conflict / missing information / wrong example / format / outside text obeyed / model limit / not a prompt problem]
Guess:          [WHY IT HAPPENS]
Proof:          [ONE SMALL CHANGE AND WHAT IT SHOWED]
Fix:            [BEFORE -> AFTER, SMALLEST CHANGE FOR THE WHOLE CLASS]
Checked with:   [THE FAILING CASE x TIMES, PLUS THE FULL TEST SET]
Result:         [Measured: … / Predicted: …]
New test case:  [ID]
```

Before you change a word, tick these off:

- [ ] This is the prompt that was really sent, with all variables filled in
- [ ] The output is complete and was not cut off
- [ ] The needed information was in the context
- [ ] The failure appears again with the same input
- [ ] No example in the prompt shows the unwanted behavior

## Answer to the user

1. Cause in one sentence, with the words in the prompt that produce it.
2. The changed lines, before and after. The whole prompt only if they want it.
3. The cases that show whether it works.
4. What stays uncertain.
