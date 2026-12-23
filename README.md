# prompt-engineering-master

A skill for Claude that writes, reviews, fixes, tests, secures and versions prompts, system prompts, few-shot sets and AI workflows. It is written for any industry and covers Claude, GPT, Gemini and open-weight models.

## Install

**Claude Code**

```bash
git clone https://github.com/usmandataforge/prompt-engineering-master ~/.claude/skills/prompt-engineering-master
```

Windows PowerShell:

```powershell
git clone https://github.com/usmandataforge/prompt-engineering-master "$env:USERPROFILE\.claude\skills\prompt-engineering-master"
```

Then run `/reload-skills` or start a new session.

**Claude app:** download this repository as a ZIP, rename the folder inside to `prompt-engineering-master`, zip it again and upload it as a skill.

## Use

```
/prompt-engineering-master write a prompt for my weekly report
/prompt-engineering-master debug [prompt and its bad output]
/prompt-engineering-master test [prompt A and prompt B]
/prompt-engineering-master secure [system prompt of a chatbot]
```

Without a word in front, the skill picks one of its ten modes itself.

## What is inside

| Folder | Contents |
| --- | --- |
| `SKILL.md` | The workflow: size, mode, case, framework, test, delivery |
| `references/` | Nine guides: anatomy, techniques, reasoning, system prompts, output, evaluation, versioning and cost, security, model differences |
| `templates/` | Five templates to fill in |
| `examples/` | Prompts for marketing, business, coding and research, and one worked case with its raw test data |
| `scripts/prompt_lab.py` | Checks, runs, scores and versions prompts. Python 3.9 or newer, no other packages |

## What was measured

The worked case compares three versions of one prompt that sorts comments for an invented candle shop. 90 answers from claude-haiku-5-5 on 2026-12-23, scored by code and by a second model that did not know the versions.

| Version | 12 known cases | 6 unseen cases |
| --- | ---: | ---: |
| First draft | 79.5 | 77.9 |
| Written rules | 96.5 | 95.9 |
| Five examples | 95.0 | 94.4 |

Details and limits: [case study](examples/capstone-comment-triage/case-study.md).

**Not measured:** the other example prompts, and `prompt_lab.py` against the live services. Its API runners were tested with local stand-ins only. Model facts were last checked on 2026-12-23.

## License

MIT, see [LICENSE](LICENSE).
