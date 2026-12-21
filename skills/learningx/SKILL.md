---
name: learningx
description: Connect a work thread or side chat to the owner's LearningX system on explicit request: break down a diff or concept, capture a generalized recall question, or run a 5-minute review drill.
disable-model-invocation: true
argument-hint: "explain <diff/topic> | capture <question> | review [subject] [N]"
---

# LearningX Work Adapter

Read `BINDINGS.md` beside this skill first to locate the LearningX repository and commands.

## Isolation contract

- Run this skill **only** when the owner invokes it explicitly (`/loutab4k-learningx` or a direct request). Never interrupt a normal work thread with learning prompts.
- Keep all learning writes inside the LearningX repository; never modify the active work repository.
- Strip all secrets, tokens, keys, passwords, private URLs, IPs and real client or proprietary identifiers before writing to LearningX. Generalize every captured question to the underlying concept or mechanism.
- Leave unrelated uncommitted edits in the LearningX repository untouched.

## Modes

Pick the mode that matches the owner's request:

1. **Break down a diff or concept (`explain`):**
   - Read the actual diff, file or design from the current workspace — never from memory.
   - Match a senior level: concise explanation of *why* and the core trade-off, plus a compact diagram when relationships matter.
   - End with 1–2 short prediction questions ("what breaks if…", "why does X happen?") and wait for the owner's answer before giving the solution.
   - Offer one-line capture into the recall queue if a real gap showed up.

2. **Quick capture (`capture`):**
   - Identify the matching subject from `progress/*.md` in the LearningX repository.
   - Formulate a generalized recall question and concise verification answer (no tabs, no newlines, no private data), pick `error_type` (`-`, `понятие`, `модель`, `синтаксис`, `невнимательность`, `перенос`, `стратегия`), and run:
     `tools/review add "<subject>" "<question>" "<answer>" "<error_type>" "<source>"`
   - When the owner confirms a real mistake or insight, append 1–2 lines to "Ошибки и открытия" in `progress/<subject>.md` (no `|` character).
   - Run `tools/check`.

3. **5-minute recall drill (`review`):**
   - Run `tools/review due [subject] [N]` (default `N=3`).
   - Present one question at a time; wait for the owner's answer in their own words without hints.
   - Grade `ok` only when the answer is complete without hints; otherwise `fail`. Record via `tools/review grade <id> ok|fail`.
   - Run `tools/check`.

## Finishing a write

After any write to the LearningX repository (`capture` or `review`):
1. Run `tools/check` and confirm `check: ok`.
2. Make a local commit in the LearningX repository without `push` (unless the owner asks to push), staging only the files this turn modified.
3. Report the saved ID(s) or grades concisely in Russian.
