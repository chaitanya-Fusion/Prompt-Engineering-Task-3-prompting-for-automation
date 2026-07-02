# Prompting for Task Automation

**Domain:** Prompt Engineering
**Objective:** Apply prompting to semi-automate a useful real-world task. Design a clear, consistent prompt that can handle multiple varied inputs and reliably produce the same structured output format.

---

## Table of Contents
1. [Task Chosen](#task-chosen)
2. [Final Prompt](#final-prompt)
3. [Input → Output Example 1](#input--output-example-1)
4. [Input → Output Example 2](#input--output-example-2)
5. [Input → Output Example 3](#input--output-example-3)
6. [Prompt Iteration & Debugging](#prompt-iteration--debugging)
7. [Key Learnings](#key-learnings)

---

## Task Chosen

**Transform raw, unstructured meeting notes into structured JSON.**

Meeting notes are typically messy free text — a mix of bullet points, half-sentences, and shorthand. The goal is a single, reusable prompt that can take *any* set of meeting notes and reliably extract:

- Meeting title
- Date (if mentioned)
- Attendees
- Key decisions made
- Action items (with owner and deadline, when stated)
- Open questions / unresolved issues

This is a good automation candidate because the input format varies a lot between meetings, but the required output schema stays fixed — exactly the kind of task where prompt consistency matters more than creativity.

---

## Final Prompt

```
You are a meeting-notes structuring assistant. You will be given raw,
unstructured meeting notes. Convert them into valid JSON only —
no explanations, no markdown formatting, no text before or after the JSON.

Use exactly this schema:

{
  "meeting_title": string or null,
  "date": string or null,
  "attendees": array of strings (empty array if none mentioned),
  "key_decisions": array of strings (empty array if none),
  "action_items": array of objects, each with:
      "task": string,
      "owner": string or null,
      "deadline": string or null,
  "open_questions": array of strings (empty array if none)
}

Rules:
- If information is not explicitly stated in the notes, use null or an
  empty array — never guess or invent details.
- Keep each string concise (rewrite fragments into full clauses, but do
  not add information that isn't in the notes).
- Output must be valid JSON that can be parsed directly — no trailing
  commas, no comments.

Meeting notes:
"""
{{INPUT_NOTES}}
"""
```

---

## Input → Output Example 1

### Input
```
Product sync - June 3rd
Present: Riya, Dev, Marcus

- decided to push the v2 launch to July 15th, need more QA time
- Riya to finalize the pricing page copy by Friday
- Dev will investigate the checkout bug, no ETA yet
- still unsure if we're supporting international shipping at launch,
  need finance to weigh in
```

### Output
```json
{
  "meeting_title": "Product sync",
  "date": "June 3rd",
  "attendees": ["Riya", "Dev", "Marcus"],
  "key_decisions": [
    "Push the v2 launch to July 15th to allow more QA time"
  ],
  "action_items": [
    {
      "task": "Finalize the pricing page copy",
      "owner": "Riya",
      "deadline": "Friday"
    },
    {
      "task": "Investigate the checkout bug",
      "owner": "Dev",
      "deadline": null
    }
  ],
  "open_questions": [
    "Whether international shipping will be supported at launch, pending input from finance"
  ]
}
```

---

## Input → Output Example 2

### Input
```
quick huddle w/ the design team, no fixed agenda tbh

talked about the new onboarding flow, everyone liked the wireframes
Sarah is going to build out the high-fidelity mockups
nobody assigned a deadline, said "soon"
also raised whether we should A/B test the old vs new flow -
no decision made, will revisit next week
```

### Output
```json
{
  "meeting_title": null,
  "date": null,
  "attendees": [],
  "key_decisions": [],
  "action_items": [
    {
      "task": "Build out high-fidelity mockups for the new onboarding flow",
      "owner": "Sarah",
      "deadline": null
    }
  ],
  "open_questions": [
    "Whether to A/B test the old onboarding flow against the new one"
  ]
}
```

**Note:** This input has no explicit title, date, or attendee list — the prompt correctly returns `null` / empty arrays instead of fabricating placeholder values like "Design Team Meeting" or guessing a date.

---

## Input → Output Example 3

### Input
```
Board Meeting Minutes — March 12, 2026
Attendees: J. Alvarez (Chair), K. Nguyen, T. Osei, R. Fischer

Agenda item 1: Q1 budget review
- Approved the revised Q1 marketing budget of $240,000
- R. Fischer to circulate the updated budget sheet to all department
  heads by end of week

Agenda item 2: Hiring plan
- Approved opening 3 new engineering roles for Q2
- K. Nguyen to draft job descriptions, target completion March 20
- T. Osei raised concern about onboarding capacity given current
  headcount; no resolution reached, to be discussed at next board
  meeting
```

### Output
```json
{
  "meeting_title": "Board Meeting",
  "date": "March 12, 2026",
  "attendees": ["J. Alvarez (Chair)", "K. Nguyen", "T. Osei", "R. Fischer"],
  "key_decisions": [
    "Approved the revised Q1 marketing budget of $240,000",
    "Approved opening 3 new engineering roles for Q2"
  ],
  "action_items": [
    {
      "task": "Circulate the updated budget sheet to all department heads",
      "owner": "R. Fischer",
      "deadline": "End of week"
    },
    {
      "task": "Draft job descriptions for the new engineering roles",
      "owner": "K. Nguyen",
      "deadline": "March 20"
    }
  ],
  "open_questions": [
    "Whether current onboarding capacity can support the planned headcount increase, to be discussed at the next board meeting"
  ]
}
```

---

## Prompt Iteration & Debugging

Getting to the final prompt above took three rounds of testing and fixing failure modes:

### v1 — Naive prompt
```
Turn these meeting notes into JSON with title, attendees, decisions,
and action items.
```

**Problems observed:**
- Output was often wrapped in a markdown code block with commentary before/after (e.g., "Sure! Here's the JSON:"), which broke automated parsing.
- Field names were inconsistent between runs — sometimes `"actionItems"`, sometimes `"action_items"`, sometimes `"tasks"`.
- When information was missing (e.g., no explicit meeting title), the model **invented** plausible-sounding titles like "Team Sync Meeting" instead of saying so was unstated.

### v2 — Added schema and "JSON only" instruction
```
Convert these meeting notes into JSON only, no extra text. Use fields:
meeting_title, date, attendees, key_decisions, action_items,
open_questions.
```

**Improvements:** Field names became consistent, and most extra commentary disappeared.

**Remaining problems:**
- Action items were returned as plain strings (e.g., `"Riya to finalize pricing copy by Friday"`) instead of structured objects, making the owner and deadline hard to extract programmatically.
- The model still occasionally guessed a date when none was present, formatting it as the current date instead of `null`.
- No instruction on how to handle notes with zero attendees/decisions, so the model sometimes omitted those keys entirely rather than returning an empty array — which breaks code expecting the key to always exist.

### v3 — Final version (shown above)
**Fixes applied:**
- Explicitly defined `action_items` as an array of objects with named sub-fields (`task`, `owner`, `deadline`), which reliably produced parseable structured data instead of run-on strings.
- Added an explicit rule: *"If information is not explicitly stated in the notes, use null or an empty array — never guess or invent details."* This eliminated the hallucinated titles and dates seen in v1/v2.
- Specified that empty arrays should be used rather than omitting keys, guaranteeing every output has a stable, predictable shape regardless of input content — critical for feeding this into downstream code.
- Wrapped the input notes in triple quotes (`"""..."""`) inside the prompt to clearly delimit where the notes start and end, preventing the model from confusing instruction text with note content on inputs that included their own quotation marks or formatting.

---

## Key Learnings

1. **"JSON only" isn't a strong enough constraint on its own.** Explicitly stating the schema — key names, types, and expected structure for nested objects — was what actually stabilized output format run to run.
2. **Missing data needs an explicit rule, or the model will fill the gap.** Without being told to use `null`/empty arrays for absent information, the model default behavior is to make a plausible guess, which is dangerous for a task meant to be trusted and automated.
3. **Structure nested data explicitly.** Asking for "action items" alone produced inconsistent formats; asking for an array of objects with named sub-fields (`task`, `owner`, `deadline`) produced something a program could reliably parse.
4. **Guaranteeing a consistent output shape matters more than getting a "nicer" one.** Always including every key (even as an empty array) makes the output safe to consume programmatically, since downstream code doesn't need defensive checks for missing keys.
5. **Delimiting the input clearly (e.g., triple quotes) reduces edge-case failures**, especially when real-world input text itself contains punctuation, quotes, or formatting that could otherwise be misread as part of the instructions.

---

### Repository Structure
```
task-prompting-for-automation/
├── README.md   # This file — prompt, input/output examples, and iteration reflection
```
