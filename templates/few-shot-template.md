# Few-shot template

Background: `../references/prompting-techniques.md`. First the plan, then the text.

## 1. Plan

| # | Kind of input | What only this example teaches | Result |
| --- | --- | --- | --- |
| 1 | Typical | Form, length, tone | |
| 2 | On the border between [LABEL A] and [LABEL B] | Which one wins | |
| 3 | Rare, but must not be missed | | |
| 4 | Information missing | How to say so | |
| 5 | Nothing to do | An empty result is right | |

Delete a row if its middle column repeats another row.

## 2. Text

```
[TASK IN ONE OR TWO SENTENCES]

[RULES THAT EXAMPLES CANNOT SHOW: order of rank, limits, what to do when something is missing]

<examples>
<example>
<input>[REAL INPUT, NAMES AND NUMBERS REPLACED]</input>
<output>[RESULT, CORRECT TO THE LAST CHARACTER]</output>
</example>
<example>
<input>[...]</input>
<output>[...]</output>
</example>
<example>
<input>[...]</input>
<output>[...]</output>
</example>
</examples>

Return only the output, in the same form.

<input>
{{input}}
</input>
```

## 3. Check

- [ ] Every example obeys every rule above it (length, facts, allowed values)
- [ ] Inputs differ in topic, length and tone. Outputs have identical form
- [ ] Labels are mixed and not grouped. No label has more than half of the examples
- [ ] No example is also a test case
- [ ] Nobody real can be recognized
- [ ] Tested against the version without examples. If it is not better, take the examples out
