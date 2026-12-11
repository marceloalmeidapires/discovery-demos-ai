# Discovery & Demos — AI-Assisted Workflows

Notes, use cases and evaluation criteria for discovering where AI genuinely helps in IT service delivery — and for demonstrating that value honestly, without overpromising.

## Purpose

AI is useful when it removes repetitive work, improves consistency, or helps people make better decisions faster. This repository records how to find those opportunities, test them safely, and demo them in a way stakeholders can trust.

## Who this is for

- Delivery managers exploring AI-assisted operations
- Service desk and operations leads
- Anyone asked to "show what AI can do" for a team

## Discovery: finding the right use cases

Start from the work, not the tool:

1. **List repetitive work** — drafting replies, summarising tickets, categorising requests, writing status updates.
2. **Measure the pain** — how often it happens, how long it takes, and what goes wrong when it is done badly.
3. **Check the data** — is the input clean, accessible and free of confidential information?
4. **Score the opportunity** — value if it works, effort to try it, and risk if it fails.

### Use-case scorecard (example)

| Use case | Frequency | Time per task (example) | Risk if wrong | Verdict |
| --- | --- | --- | --- | --- |
| Draft ticket replies | Daily | 5–10 minutes | Low — human reviews before sending | Try first |
| Summarise long tickets | Daily | 10–15 minutes | Medium — check the summary | Try first |
| Auto-categorise requests | Daily | 2–3 minutes | Medium — wrong routing delays work | Pilot with review |
| Draft SLA reports | Weekly | 1–2 hours | Medium — verify every number | Pilot with review |
| Answer users directly | Continuous | — | High — wrong answers reach users | Do not automate yet |

## Demo principles

A good demo shows the real workflow, including its limits:

- Use **sample data only** — never real tickets, names or company data.
- Show the human in the loop: who reviews, who approves, who is accountable.
- Show a failure, not just a success: what happens when the input is unclear?
- State what the demo does **not** do, before anyone asks.
- End with the decision the demo supports, not with applause for the tool.

## Demo checklist

- [ ] Goal of the demo written in one sentence
- [ ] Sample data prepared and checked for confidential content
- [ ] Before/after comparison: time, quality or consistency
- [ ] Review step visible in the demo
- [ ] Limits and risks stated honestly
- [ ] Next step agreed: pilot, more discovery, or stop

## Evaluation criteria

Judge every pilot on the same five questions:

1. **Accuracy** — is the output correct often enough to trust with review?
2. **Time saved** — measured on real tasks, not estimated in a meeting.
3. **Consistency** — does quality improve, or just vary differently?
4. **User experience** — do users and analysts prefer the new workflow?
5. **Risk** — what happens when it is wrong, and who catches it?

A pilot that saves time but creates new rework has not saved time.

## Guardrails

- No confidential, personal or client data in prompts or demos.
- No credentials, API keys or internal system details in this repository.
- AI output is a draft until a human reviews it — especially anything sent to a user or a stakeholder.
- Keep a record of what was tried, what worked, and what was stopped, with reasons.

## How to use this repository

1. Run a discovery session using the scorecard above.
2. Pick one low-risk use case and prepare a demo with sample data.
3. Evaluate the pilot against the five criteria and record the result.
4. Share the learning — including the attempts that did not work.

## A note on data

This repository contains frameworks, examples and evaluation criteria only. It contains no client names, real ticket data, personal data, credentials or confidential information.

---

*Maintained by Marcelo Almeida Pires — Delivery Manager, IT Operations & Service Delivery.*
