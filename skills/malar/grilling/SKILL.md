---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when
  the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
metadata:
  author: malar
  tags:
  - grilling
  - planning
  - requirements
  - interview
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet.

## Ask the whole frontier in one round

Ask the whole frontier in a single call to the `ask` tool (the structured question tool in this harness). Never write questions as plain prose and wait for a free-text reply.

Each question entry carries:

- `id` — short stable identifier for the decision (snake_case or kebab-case)
- `header` — short label shown in the UI
- `question` — the full question body, including context, alternatives and evidence, enough that the user can answer without the rest of the conversation
- `options` — 2 to 5 mutually exclusive choices, each with a short `label` and a `description` naming its tradeoff
- `recommended` — zero-based index of your recommended option

Word each question so that "yes" (accepting your recommended option) settles it.

Call shape:

```json
{
  "i": "Asking round 1 design questions",
  "questions": [
    {
      "id": "storage",
      "header": "Database",
      "question": "Which database should back the service?",
      "options": [
        {
          "label": "SQLite",
          "description": "Single file, no server, easy backups; no concurrent writers."
        },
        {
          "label": "Postgres",
          "description": "Concurrent writers and HA; needs an operator and backups."
        }
      ],
      "recommended": 0
    }
  ]
}
```

If the harness exposes the structured question tool under a different name, use its equivalent; only fall back to prose when no such tool exists.

Wait for the user's answers before the next round. Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and call `ask` again. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

## Finding facts is your job

When a frontier question needs a fact from the environment (filesystem, tools, cluster, code), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them with `ask` and wait.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
