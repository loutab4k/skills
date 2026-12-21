---
name: explain
description: Explain architecture, diffs, code reviews, or complex concepts in the clearest visual form — automatically choosing between short text, a crisp blueprint diagram/table, or an interactive HTML widget rendered inline. Use when explaining system architecture, walking through a non-trivial diff or review, comparing trade-offs, or when the user asks to understand how something works. Keep short factual answers as plain text.
argument-hint: "The topic, diff, architecture, or review to explain"
---

# Explain

Read `BINDINGS.md` beside this skill first for the local renderer and inline preview tools.

## 1. Read the source first

Read the actual code, diff, review, doc, or log — never answer from memory. Keep real identifiers, numbers, and conditions from the source.

## 2. Pick the lowest rung that carries the point

- **Rung 1 — Plain text:** short factual answers, single-file questions, or simple lists where a diagram adds no clarity.
- **Rung 2 — Blueprint graphic / structured diff / table:** when relationships, flows, before/after semantics, or multi-column metrics matter (architecture overview, PR diff summary, review + check breakdown). Render via the local Intelligent UI kit (`BINDINGS.md`) in the Emil Kowalski / Interaction Lab visual language: monochrome surface, one electric-blue accent, `[ BRACKET ]` headers, dotted connectors, tabular figures, zero card clutter.
- **Rung 3 — Interactive widget:** when clicking tiers, switching scenarios, or inspecting nodes makes the mechanism click faster than static text. Use the kit's `interactive` view or a self-contained HTML file in the same design language.

## 3. Render and verify inline

1. Generate the self-contained HTML (using the kit in `BINDINGS.md` when its primitives fit, so layout, theme tokens, and mobile responsiveness are consistent).
2. Preview at desktop (`728px`) and mobile (`390px`) widths with the client's HTML preview tool and confirm zero console errors and clean layout.
3. Render inline in the thread with the measured height. Never repeat or narrate what the visual already shows; put only the key takeaway, decision, or next step in text.

## 4. Fact check

Compare the visual against the source and restore any condition, limit, or number that simplification dropped.
