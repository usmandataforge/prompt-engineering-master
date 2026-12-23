# Master prompt template

Two versions. Start with the short one. Move to the full one when a real answer shows that something is missing. Delete every line that no answer would miss, and remove all [BRACKETS] before use.

## Short

For one-off work and chat windows.

```
[VERB + RESULT] for [READER], who will [USE].

[TWO OR THREE FACTS THAT CHANGE THE ANSWER]

<[INPUT NAME]>
{{input}}
</[INPUT NAME]>

[FORM: parts, length in numbers, language]. [WHAT TO LEAVE OUT].
If [INFORMATION] is missing, [SAY SO / ASK / WRITE "OPEN"].
```

Filled in:

```
Write a reply to the landlord for me. I want the heating repaired without starting a fight.

The heating has been cold since Monday. I called twice, on Tuesday and on Thursday. Our lease promises repairs within three working days.

<email_from_landlord>
{{email}}
</email_from_landlord>

At most 120 words, polite and firm, in the language of his email. End with one clear question. If his email answers something I did not mention, tell me before the draft.
```

## Full

For prompts that will be reused. The words in the left margin of your plan (objective, role and so on) do not have to appear in the prompt.

```
# Task
[WHAT TO PRODUCE] so that [WHO] can [DO WHAT].

# Background
[FACTS THE MODEL CANNOT KNOW. One source, with a date if it can go stale]

# Input
You receive <[NAME]>: [WHAT IT IS, WHO WROTE IT, WHAT IS OFTEN WRONG WITH IT].

# How to work
1. [ONLY IF THE ORDER MATTERS]
2. [DECISION RULES IN ORDER OF RANK]

# Limits
- [LIMIT THAT CAN BE CHECKED], because [REASON].
- If [RULE A] and [RULE B] collide, [WHICH ONE] wins.

# When something is missing
- [FACT NOT GIVEN]: [WHAT TO WRITE]
- [REQUEST UNCLEAR]: [ASSUME AND SAY SO / ASK ONE QUESTION]
- [OUT OF SCOPE]: [WHAT TO SAY]

# Output
[FORM, ORDER OF PARTS, LENGTH PER PART, LANGUAGE]
Return only this, without introduction or closing remark.

<[NAME]>
{{input}}
</[NAME]>
```

| Element | Where it lives above | Leave out when |
| --- | --- | --- |
| Objective | Task | Never |
| Target model and abilities | Not in the prompt. In the version header and in the API settings | |
| Role | One sentence before "Task" | It adds no knowledge, viewpoint or reader |
| Context | Background | Nothing special to know |
| Inputs | Input, and the tag at the end | Nothing changes from run to run |
| Step structure | How to work | The way does not matter |
| Constraints | Limits | |
| Examples | Between Limits and Output (`few-shot-template.md`) | Zero-shot works |
| Output and quality | Output | Never in reused prompts |
| Missing information | Its own part | One-off use |
| Validation, success criteria | Mostly in the test set (`evaluation-template.md`) and in code | |

For APIs, everything above the last tag goes into the system message and the tag with the input into the user message.

## File header for reused prompts

```
---
name: [WHAT-IT-DOES]
version: 1.0.0
target: [MODEL, EFFORT]
status: draft
---
```
