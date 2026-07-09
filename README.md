# BPDeckSkill

BPDeckSkill is an AI skill for turning startup notes, websites, research proposals, messy outlines, and rough slides into investor-ready BP decks, business-plan PPTs, pitch decks, fundraising decks, and strategic partner decks.

It is built as a complete Claude/Codex-style skill folder with a router `SKILL.md`, reusable core guidance, stage-specific deck arcs, and on-demand references for audit, investor Q&A, science translation, design, market logic, and traction.

## When to use it

Use BPDeckSkill when you need to:

- Create a new BP deck from startup notes, a website, a product description, founder interview notes, or a messy outline.
- Review and improve an existing BP, pitch deck, investor deck, 商业计划书, or 融资PPT.
- Turn a research proposal, grant, scientific discovery, biotech concept, healthcare workflow, AI tool, or research platform into an investor-ready business-plan deck.
- Prepare for investor meetings with red-team questions and objection handling.
- Build a strategic partner or BD deck with a concrete pilot or partnership ask.

The skill is useful for founders, scientists, consultants, incubators, accelerators, AI builders, startup operators, and venture studio teams.

## Repository structure

```text
bp-deck-skill/
├── README.md
├── bp-deck/
│   ├── SKILL.md
│   ├── manifest.yaml
│   ├── static/
│   │   ├── core/
│   │   └── stage-arcs/
│   └── references/
└── examples/
```

## Installation

### Claude/Codex-style local skill installation

1. Copy the `bp-deck/` folder into your agent or assistant skill directory.
2. Ensure the skill loader can read `bp-deck/SKILL.md`.
3. Start a new session and ask for a BP deck, business-plan PPT, pitch deck, investor deck, 商业计划书, or 融资PPT.

Example:

```bash
cp -R bp-deck ~/.codex/skills/bp-deck
```

Adjust the destination for your specific skill runtime.

## How the skill works

The router in `bp-deck/SKILL.md` requires the assistant to:

1. Read `manifest.yaml`.
2. Load the always-on core files.
3. Classify the deck as `concept`, `pre_seed`, `seed`, `series_a`, `grant_to_startup`, or `strategic_partner`.
4. Load only the matching stage arc.
5. Load deeper references only when needed.
6. Prioritize a real `.pptx` when the user asks for slides, BP, PPT, PowerPoint, or deck output.
7. Avoid fabricating business, market, financial, customer, partnership, regulatory, or scientific facts.

## Example prompts

### Create BP from startup notes

```text
Use the bp-deck skill. Create an investor-ready BP deck from these startup notes. Classify the stage, build the slide spine, draft claim-style slide titles, and produce a .pptx if possible.
```

### Review an existing BP

```text
Use the bp-deck skill. Review this pitch deck as a skeptical seed investor. Identify blockers, score the deck, rewrite weak slide titles, and propose a revised slide order.
```

### Turn a research proposal into a biotech startup BP

```text
Use the bp-deck skill. Convert this grant proposal into a biotech startup business-plan PPT. Translate scientific aims into unmet need, product hypothesis, validation path, IP/regulatory risks, milestones, and investor ask.
```

### Create a seed fundraising deck

```text
Use the bp-deck skill. Build a 12-slide seed fundraising deck from these customer notes, traction metrics, product screenshots, and GTM assumptions. Do not invent missing numbers.
```

### Create a strategic partner deck

```text
Use the bp-deck skill. Create a strategic partner deck for a pharma BD meeting. Focus on mutual value, integration, validation, economics, risk reduction, and a concrete pilot ask.
```

## Expected outputs

Depending on the request, the skill can produce:

- A `.pptx` deck.
- A slide-by-slide outline.
- Speaker notes.
- Investor Q&A preparation.
- A QA/red-team report.
- A revised deck structure and rewritten slide copy.
- A fact/assumption ledger for missing evidence.

## Non-fabrication rule

BPDeckSkill does not invent traction, customers, market size, financial projections, competitors, partnerships, IP status, regulatory status, clinical results, or scientific claims. If a fact is missing, the skill labels it as an assumption or asks for the required input.
