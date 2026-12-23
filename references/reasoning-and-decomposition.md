# Reasoning, decomposition and workflows

For the mode AI Workflow Architect. Contents: who does the thinking, when it helps, planning, maths, coding and research, one call or several, workflow patterns, the step contract, a worked workflow.

## Who does the thinking

| Model setup | Prompt like this |
| --- | --- |
| **Reasoning model, or thinking switched on** (Claude 4.6 and later, GPT-5 family and later, Gemini 3) | Give the goal, the limits, the material and how to check the result. Set the effort in the API or app. Do not prescribe thinking steps, and do not ask it to print its reasoning |
| **Thinking off, or a small model without it** | Ask for a short analysis first and the answer after it, in separate tags, so that your code can drop the first part |

"Think step by step" was useful for older models. On reasoning models it adds nothing or makes them ramble, and some current Claude models can refuse a request to write out their reasoning. If the user needs to see *why*, ask for a justification as part of the product: "Give the two facts that decided it." That is an explanation for the reader and not a record of the model's thinking.

Set the effort by measuring: run the test set at the default, then one step lower and one higher. Take the lowest that passes.

## When extra reasoning helps

| Helps | Does nothing or harms |
| --- | --- |
| Several conditions that interact | Lookup, short classification with clear labels |
| Calculations, dates, comparisons (better still: a code tool) | Rewriting, translation, tone |
| Planning under limits | Creative first drafts |
| Finding the cause of an error | Tasks where the facts are missing. More thinking invents better-sounding answers |
| Checking a draft against criteria | High volume where every second counts |

## By type of work

**Planning.** Give the goal, the fixed points, the resources and what counts as done. Ask for a plan with dependencies and the riskiest assumption first. Let a person approve the plan before anything is carried out.

**Maths and data.** Language models calculate unreliably without tools. Let code calculate and let the model decide what to calculate: "Use the code tool for every calculation and report the formula." Without a tool, ask for the numbers used, the formula and the result, and recalculate them in your application.

**Coding.** Give the error, the expected behavior, the relevant files and the command that proves success. "Fix the cause, then run the tests" beats a list of suspected lines. Ask for the smallest change that works.

**Research.** Separate finding, reading and judging. Ask for source and quote per claim before the synthesis, and allow "the sources do not say".

## One call or several

Keep it in one call as long as that passes the test. Every extra call adds cost, waiting time and a place where information gets lost.

Split when at least one of these is true:

- You need to check or approve something in the middle.
- The steps need different material, models, tools or permissions.
- One part must not see what another part sees (untrusted text and powerful tools, or an author and an independent reviewer).
- The parts can run side by side, and time matters.
- One long prompt keeps dropping one of its jobs, although the rules are clear.

A split along the lines of "first think, then write" is not a reason. Reasoning models do that inside one call.

## Workflow patterns

| Pattern | Use when | Watch out for |
| --- | --- | --- |
| **Chain:** A, then B, then C | The steps are always the same | Errors travel. Check after each step |
| **Router:** classify, then one of several prompts | Different kinds of input need different handling | A wrong route. Add "unsure" as a route to a person |
| **Parallel parts** | Sections are independent, or one input needs several separate checks | Contradictions when the parts are joined |
| **Voting:** the same question several times | A single wrong answer is expensive | Cost times n. All votes can share one blind spot |
| **Draft, review, revise** | Quality can be described in criteria | Endless polishing. Set a maximum of rounds, usually one or two |
| **Coordinator and workers** | The subtasks only become clear on the way | Hard to predict and to test. Limit steps and budget |
| **Agent with tools** | The path cannot be known in advance | Powers. See the Rule of Two in `prompt-security.md` |
| **Human gate** | Money, publication, deletion, legal or personal effects | People who click yes without reading. Show the exact action, short |

Start with the simplest pattern that passes. Plain code between the steps (rules, lookups, date checks) beats another model call whenever a rule can be written down.

## The contract of a step

Every step in a workflow gets one row. If a cell stays empty, the workflow is not finished.

| Field | Question |
| --- | --- |
| Name and purpose | What is better after this step? |
| Input | Which fields, from where, trusted or not? |
| Done by | Code, model (which one, which effort) or person? |
| Output | Exact fields and types. Schema, if the next step is code |
| Check | Which test decides whether the result may go on? |
| If it fails | Try again once with the error, use a fallback, or hand it to a person. Never go on silently |
| May touch | Which data and tools, and nothing else |

Pass on fields and not whole conversations. Give each step the facts it needs, in the same words, from one source.

## A worked workflow: from idea to scheduled post

For a social media manager with several clients. Design only, so all effects are Predicted.

| Step | By | Input | Output | Check | If it fails | May touch |
| --- | --- | --- | --- | --- | --- | --- |
| 1 Brief | Person, form | Client, goal, offer, date, links | Brief with fixed fields | Code: no required field is empty | Back to the person with the field name | Brief table |
| 2 Facts | Code | Client ID | The client's fact sheet and voice samples | Code: the sheet is younger than 90 days | Ask the client | Reads one client's folder |
| 3 Three ideas | Model, medium effort | Brief, facts | `ideas[3]`: message, format, why it fits | Code: three different formats | Once more, then a person | Nothing |
| 4 Choice | **Person** | Ideas | One idea, with changes | None, a person decides | Back to step 3 | Brief table |
| 5 Post package | Model | Idea, facts, voice | JSON: caption, first line, image brief, alt text, hashtags, gaps | Code: limits of the platform, no number that is missing in the facts | Once more with the exact error | Nothing |
| 6 Review | Second model call that sees no author notes | Package, facts, checklist | List of problems, or empty | Code: list is empty | Back to step 5, one round at most | Nothing |
| 7 Approval | **Person** | Final post as it will look | Yes, or changes | A clear yes. Silence is no | Back to step 5 with the comment | Status of this post |
| 8 Schedule | Code | Approved package | Entry in the calendar | Code: ID and time are returned | Alarm to the person | Calendar of this client only |

Why it is cut this way: the choice in step 4 is cheap for a person and expensive to correct later. The reviewer in step 6 judges better without the author's reasons. No model call can publish anything. Prompts for steps 3, 5 and 6 are in `../examples/marketing-prompts.md`.
