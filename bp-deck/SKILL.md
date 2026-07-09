---
name: bp-deck
description: Build, review, and improve BP decks, business-plan PPTs, pitch decks, fundraising decks, investor decks, 商业计划书, and 融资PPT for startups, science ventures, AI products, healthcare companies, and strategic partnership conversations.
---

# BP Deck Skill Router

Invoke this skill when the user asks to create, revise, audit, red-team, or convert material into a BP deck, business-plan PPT, pitch deck, fundraising deck, investor deck, 商业计划书, or 融资PPT.

## Required routing steps

1. Read `manifest.yaml` first.
2. Read every path listed under `always_load`.
3. Classify the work into exactly one supported `stage` value: `concept`, `pre_seed`, `seed`, `series_a`, `grant_to_startup`, or `strategic_partner`.
4. Load only the matching stage arc from `static/stage-arcs/`.
5. Load files from `references/` only when the task needs them: audit, investor Q&A, science/biotech, design, market/traction, or examples.
6. If the user asks for slides, BP, PPT, deck, or PowerPoint, prioritize creating or revising a real `.pptx` deck, not only an outline.
7. Never fabricate traction, customers, competitors, market data, financials, regulatory status, IP status, clinical results, scientific claims, or partnerships. Label assumptions clearly and ask for missing facts when needed.

## Operating mode

Build decks as investor arguments. Review existing decks by identifying blockers, revising weak slides, and producing a practical QA report. Keep writing concise, evidence-based, and specific to the company stage.
