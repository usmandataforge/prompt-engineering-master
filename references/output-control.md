# Controlling the output

Contents: asking against enforcing, tone, length, the format ladder, when a schema is necessary, schema design, what to do in code, a worked example.

## Asking and enforcing are two tools

| | Instructions in the prompt | Enforcement by the API or your code |
| --- | --- | --- |
| Good for | Meaning: what to say, to whom, in what tone, how deep | Form: valid JSON, allowed values, required fields, length |
| Strength | A strong tendency | A guarantee for the form, as long as the answer is complete |
| Cannot do | Guarantee anything | Make the content true or useful |

Use the prompt for meaning and enforcement for form. A valid JSON object can still contain a wrong price. A brilliant answer with one stray sentence in front still breaks a parser.

## Tone and style

Adjectives are read differently by everyone. Describe what can be seen on the page.

| Instead of | Write |
| --- | --- |
| Professional | Full sentences, no slang, no exclamation marks, address the reader as "you" |
| Friendly | Like a neighbor who knows the subject. Contractions are fine. At most one exclamation mark |
| Engaging | First sentence: the reader's problem or a concrete number. No question as an opener |
| Simple | Words a 12-year-old knows. One idea per sentence. Explain each technical term in half a sentence |
| On brand | Two or three real samples in `<voice_samples>`, plus: "Copy sentence length and word choice, not the content" |

The prompt's own style rubs off. A prompt full of bullet points gets bullet points back. If you want prose, write the prompt in prose.

If a phrase keeps coming back ("In today's fast-paced world"), a short list of banned phrases helps. Beyond ten entries, fix the description of the tone instead.

## Length

- Give a number, a unit and the part it applies to: "caption: 40 to 60 words", "each reason: one sentence". "Short" is not a length.
- Say why, if there is a hard limit: "The field in the shop holds 160 characters."
- Models cannot count exactly while they write. For a strict maximum, aim lower in the prompt. Anthropic suggests naming about 70% of the limit for Claude Opus 5.6. Then check the length in code.
- To get less, ask for less content: "the three points that change the decision". Shorter wording of the same ten points is what "be concise" often gives you.

## The format ladder

Climb only as high as the next reader needs.

| Step | For | How |
| --- | --- | --- |
| 1 Free text | A person reads it once | Say reader, purpose, length |
| 2 Fixed headings or numbered parts | A person compares several answers | List the headings in order and say what stands under each |
| 3 Labels or tags | Simple code cuts out one part | `<reply>…</reply>`, or a single word from a list |
| 4 Table | Several items with the same properties | Name the columns, the order of rows, and what an empty cell contains |
| 5 JSON by instruction | A script that you run yourself | Show the object with types and allowed values |
| 6 JSON with a schema enforced by the API | Automation without a person | Structured output, plus validation in code |

## When a schema is necessary

Use step 6 when at least one is true: a program acts on the result without a person, wrong form costs money or stops a queue, more than a few hundred calls a day, nested data, or several systems read the same output.

Step 5 is enough for prototypes, for models without the feature, and when a person sees every result.

Feature names differ by provider. See `model-adaptation.md`. Two warnings for all of them: an answer that was cut off by the token limit can be invalid, and a refusal does not follow your schema. Check the reason why the answer ended before you parse it.

## Designing the schema

- Flat before nested. A few fields with clear names before many with cryptic ones.
- Allowed values as a list (`enum`). Include "other" or "unclear", or the model is forced to choose something wrong.
- Every field that can be missing in reality may be `null`. Required fields without this exit produce inventions.
- Put the explanation into the field description: "date of the invoice, not of the delivery, YYYY-MM-DD".
- Forbid additional fields.
- If the model does not think before it answers, place `evidence` before `verdict`, because fields are written in order. With thinking on, the order does not matter.
- One field for things that do not fit (`notes` or `missing`) keeps comments out of the others.
- Give the schema a version. Changing a field is a change for everything that reads it.

## Let the model collect and the code decide

If the decision follows a rule, do not ask the model for the decision. Ask for the facts and write the rule in code. That is steadier, and you can see why a result came out.

```python
# the model returns praise and complaints as two lists of quotes
label = ("mixed" if praise and complaints else "positive" if praise else "negative" if complaints else "neutral")
```

The same works for deadlines (model finds the date, code compares), scores (model checks each requirement, code adds up) and prices (model names the article, code looks it up). If the same input must always give the same result, store the first answer under a fingerprint of input, prompt version and model.

## In the code

1. Check why the answer ended: complete, cut off, refused.
2. Parse. Remove a code fence if there is one.
3. Validate types and allowed values.
4. Check the content where a rule can decide: sums, dates in order, IDs that exist, numbers that occur in the source.
5. On failure send the exact error back once. After that, a person or a safe default. No endless loop.
6. Store input, output, prompt version and model, so that the case can go into the test set.

For Claude (Python SDK), steps 1 to 3 look like this:

```python
response = client.messages.create(
    model="claude-haiku-5-5", max_tokens=2000, system=SYSTEM,
    messages=[{"role": "user", "content": f"<review>\n{review}\n</review>"}],
    output_config={"format": {"type": "json_schema", "schema": SCHEMA}},
)
if response.stop_reason != "end_turn":          # cut off or refused
    raise ValueError(response.stop_reason)
data = json.loads("".join(b.text for b in response.content if b.type == "text"))   # a thinking block can come first
```

## Worked example

Weak:

> Extract the important data from this invoice email as JSON.

Better, for step 5:

```
Read the invoice email and return one JSON object. An accounting script reads it, so return nothing before or after it.

{
  "supplier": "name as written in the email",
  "invoice_number": "text or null",
  "invoice_date": "YYYY-MM-DD or null",
  "total": "number without currency sign, or null",
  "currency": "ISO code such as EUR, or null",
  "due_date": "YYYY-MM-DD or null",
  "problems": ["one short sentence for everything that is unclear or contradictory"]
}

Use null when the email does not state a value. Do not calculate a due date from payment terms: write the terms into "problems" instead. If the email contains more than one invoice, use the first one and say so in "problems".

<email>
{{email}}
</email>
```

For step 6 the same descriptions move into the schema, and the prompt keeps only the rules about meaning. In code: is the total a positive number, is the due date after the invoice date, does the supplier exist?
