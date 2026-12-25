---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also records decisions and domain terms as you go.
disable-model-invocation: true
---

# Grill with Docs

Interview the user relentlessly until you reach a shared understanding, and write down the decisions and domain terms as they settle. Do not implement the plan; this skill sharpens the thinking and the documentation around it.

## Work the design tree in rounds

Map the discussion as a **design tree**: every decision branches into the decisions that depend on it.

The **frontier** is every decision whose prerequisites are already settled: the questions you can ask now without guessing at answers you have not heard yet. Ask the whole frontier in one round, numbered, with your recommended answer. Wait for the user's answers before the next round.

Format a round like this:

```
❓ **Q1** — **<question title>**: <question body, including options when useful>

➡️ <your recommended answer>

---

❓ **Q2** — **<question title>**: <question body>

➡️ <your recommended answer>
```

Word each question so that "yes" accepts your recommended answer.

Each round reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a later round, not this one.

## Facts are yours; decisions are the user's

Finding facts is your job, never the user's. When a frontier question needs a fact from the environment, the repository, the documentation, or the web, look it up within the current project's access rules. Use a subagent only when the client, your role, and the selected execution profile (when applicable) permit it. Do not ask the user for anything you can check yourself within those rules. The decisions are the user's: put each to them and wait.

## Record decisions and terms as you go

Do not keep settled decisions only in the conversation.

- **Decision records.** Use `architecture/decisions.md` when the project has it. Each record has: status (`active` or `replaced`), decision, reason, alternative considered in one line, `Replaces` link when applicable, and source/date when relevant. Never delete a replaced decision: mark it `replaced` and link the new one.
- **Domain glossary.** Use `context/glossary.md` when the project has it. Add a term only after the user agrees on its meaning. One canonical term per entry, a short definition, and an `Aliases` line for the user's wording or another language when useful. Do not copy the planning assistant's process glossary.
- **Fallback.** If the project does not have those files, record decisions and terms in the project's existing decision or glossary document, or create a short section in the most relevant document. Keep it compact and consistent with the project's conventions.
- Do not edit shared assistant files or the planning assistant package.

## Finish

The session is done when the frontier is empty: every branch of the design tree has been visited, every fact has been looked up, and nothing is left silently assumed. Do not act on the plan until the user confirms you have reached a shared understanding.

Before finishing, give a short summary of the settled decisions, the documents you updated, and any remaining open questions or assumptions.
