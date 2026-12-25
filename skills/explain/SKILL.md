---
name: explain
description: Explain architecture, diffs, code reviews, or complex concepts in the clearest visual form — automatically choosing between short text, a crisp blueprint diagram/table, or an interactive HTML widget rendered inline. Use when explaining system architecture, walking through a non-trivial diff or review, comparing trade-offs, or when the user asks to understand how something works. Keep short factual answers as plain text.
argument-hint: "The topic, diff, architecture, or review to explain"
---

# Explain

Read `BINDINGS.md` beside this skill first for the local renderer, catalog CLI, and inline preview tools.

## 1. Read the source first

Read the actual code, diff, review, doc, or log — never answer from memory. Keep real identifiers, numbers, and conditions from the source.

## 2. Pick the lowest rung that carries the point

- **Rung 1 — Plain text:** short factual answers, single-file questions, or simple lists where a diagram adds no clarity.
- **Rung 2 — Blueprint graphic / structured diff / table:** when relationships, flows, before/after semantics, or multi-column metrics matter (architecture overview, PR diff summary, review + check breakdown). Render via the local Intelligent UI kit (`BINDINGS.md`) in the sharp monochrome blueprint language: one electric-blue accent, `[ BRACKET ]` headers, tabular figures, zero card clutter.
- **Rung 3 — Interactive widget:** when clicking nodes, switching tabs, scrubbing parameters, or exploring formula models makes the mechanism click faster than static text. Inspect the live component catalog (`BINDINGS.md`) and validate specs before rendering.

## 3. Keep provenance honest (`fact` / `estimate` / `sim`)

Mark every visual's epistemic source explicitly: `fact` for measured code/git/test/log outputs, `estimate` for bounded approximations, and `sim` for interactive formula models. Never present simulated or estimated numbers as measured facts.

## 4. Render and verify inline

1. Generate the self-contained offline HTML via the kit in `BINDINGS.md` (and run its validator and mechanical linter when configured).
2. Preview at desktop (`728px`) and mobile (`390px`) widths with the client's HTML preview tool and confirm zero console errors, zero horizontal overflow, and clean layout.
3. Render inline in the thread with the measured height. Never repeat or narrate what the visual already shows; put only the key takeaway, decision, or next step in text.

## 5. Fact check

Compare the visual against the source and restore any condition, limit, or number that simplification dropped.
