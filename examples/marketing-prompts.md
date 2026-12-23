# Marketing prompts

Five prompts to adapt. They were checked with `prompt_lab.py lint` and designed with the rules of this skill, but they have **not been measured**. Prompt 5 is the exception and links to a real test. Fill in the `{{placeholders}}`, then try three of your own inputs.

Shared rule for all of them: facts, prices, results and reviews come only from the material that you put in. A missing fact becomes a visible gap.

## 1. Find the brand voice in real texts

Run once per client. Its result goes into the other prompts as `{{voice}}`.

```
Describe how this company writes, so that somebody else can write new posts that sound the same.

<samples>
{{samples}}
</samples>

Return:
1. Sentences: typical length, beginnings, use of questions and fragments.
2. Words: ten words or phrases they really use, and the forms of address.
3. Attitude: what they joke about, what they never joke about, how they talk about their own product.
4. Habits: emoji, punctuation, capitals, line breaks, hashtags. Give frequencies, for example "about one emoji in every third post".
5. What they never do. List only what the samples support.
6. Two new sentences about an everyday topic in this voice, as a test.

Quote a short example for points 1 to 4. If fewer than five samples are given or they contradict each other, say so first and mark uncertain points with "(weak evidence)".
```

Why it works: it asks for things that can be counted and quoted. "Friendly and modern" cannot slip in, because every point needs evidence.

## 2. Three ideas for a post (step 3 of the workflow)

```
Suggest three ideas for one social media post. The account manager will choose one, so the ideas have to differ in approach and not only in wording.

<brief>
{{brief}}
</brief>
<facts>
{{facts}}
</facts>

For each idea give:
- Message: the one thing people should remember, in one sentence.
- Format: single image, carousel, short video or story, and why this message needs it.
- Opening: the first line or the first two seconds.
- Reason to stop: what is in it for the reader who does not know the brand.
- Needed: photos, footage or facts that are still missing.

Use only the facts above. Each idea must rest on something that is true for this company and would not fit any competitor. If the brief allows only one or two honest ideas, give fewer and say why.
```

## 3. Post package from an approved idea (step 5 of the workflow)

System prompt, stays the same for all posts of a client:

```
You turn approved ideas into finished posts for {{client}}. The account manager checks and schedules them.

<voice>
{{voice}}
</voice>
<facts>
{{facts}}
</facts>

- Write in {{language}} and in the voice above.
- The first line has to work alone, because the app cuts the text after it.
- Every number, price, date and result comes from the facts. If the idea needs a fact that is not there, write [NEEDED: what] at that place and list it under "gaps".
- One call to action, the one from the brief.
- alt_text describes what can be seen, for people who cannot see the picture. No advertising in it.
- Hashtags: three to five that describe the topic or the place.

Return only this JSON object:
{"first_line": "at most 12 words", "caption": "40 to 90 words including the first line", "call_to_action": "one sentence", "image_brief": "what the picture shows, 30 to 60 words, no text inside the picture", "alt_text": "at most 25 words", "hashtags": ["without the # sign"], "gaps": ["missing facts, or empty"]}
```

User message:

```
<approved_idea>
{{idea}}
</approved_idea>
<brief>
{{brief}}
</brief>
```

In the application: compare numbers with the facts, count the words, stop if `gaps` is not empty.

## 4. Reviewer for finished posts (step 6 of the workflow)

A second call that does not know the author's reasons.

```
Check this post before a client sees it. You did not write it.

<post>
{{post}}
</post>
<facts>
{{facts}}
</facts>
<rules>
{{rules}}
</rules>

Look for, in this order:
1. Statements that the facts do not support, including implied ones ("everybody's favorite").
2. Violations of the rules.
3. Places where a reader who does not know the company would not understand something.
4. Phrases that any other company could use word for word.

Return a table: quote, problem, suggested wording. At most six rows, the most serious first. If nothing is wrong, write "No problems found" and nothing else. Do not add praise and do not rewrite the whole post.
```

Why it works: the exit "No problems found" matters. Without it, reviewers invent small complaints.

## 5. Sort comments and draft replies

Measured. Prompt, facts, 18 test cases and results are in `capstone-comment-triage/`. Start from `capstone-comment-triage/prompts/v1-rules.md`, exchange the facts, go through the seven categories with the client, and run the test set with your own cases.

## Which part to change for which client

| Changes per client | Stays |
| --- | --- |
| Voice, facts, language, forbidden topics, call to action | Fields, limits, handling of gaps, review questions |

Keep the left column in files of its own. Then ten clients need one prompt and not ten.
