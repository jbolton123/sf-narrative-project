# SF Narrative Project — Salesforce Design Kit

Reusable static design system for building Salesforce customer-facing storytelling pages.

## Stack
Vanilla HTML/CSS/JS — no build tool, no framework, no CMS.

## Quick Start

```bash
# Preview pages locally
python3 -m http.server 8000
# → http://localhost:8000

# Validate design before committing
# 1. Check STYLE-GUIDE.md compliance
# 2. Verify fonts load (Salesforce Sans + Avant Garde For Salesforce Demi)
# 3. Confirm 80/20 color ratio (DevTools inspection)
# 4. Test responsive breakpoints (mobile/tablet/desktop)
```

## Directory Structure

```
sf-narrative-project/
├── CLAUDE.md              # This file
├── STYLE-GUIDE.md         # Brand voice, copy guidelines, persuasion guardrails
├── SLIDE-PRINCIPLES.md    # Slide design rules, color assignments, icon map
├── tokens.css             # Design tokens (colors, spacing, typography)
├── components.css         # Reusable component library
├── gate.js                # Visitor authentication + localStorage
├── cloudflare-worker.js   # Visit tracking → GitHub
├── *.html                 # Reference implementations (see below)
└── assets/
    ├── fonts/             # Salesforce Sans (all weights) + Avant Garde For Salesforce Demi
    ├── icons/
    │   ├── 2d/           # 2D product icons (USE in narrative pages)
    │   └── *.png         # Legacy standalone icons
    ├── logos/             # Official SVG logos (use these, NOT legacy JPEGs)
    ├── characters/        # Character illustrations
    └── graphics/          # Supporting visuals
```

## Reference Implementations

Study these before building new pages/decks:

| File | Purpose |
|------|---------|
| `sf-composer.html` | Main narrative template (10-section structure) |
| `cw-deck.html` | Claude Workforce deck — Reveal.js slide example |
| `chip-variants.html` | Component variant patterns (chips, badges, pills) |
| `vax-data360-perfect.html` | Complete customer intelligence deck |
| `data-cloud.html` | Data Cloud narrative example |
| `styleguide-test.html` | Design system validation page |

## Narrative Structure (10 Sections)

Nav → Hero → Why Now → The Gap → Stack → Beachheads → Scale → Proof → Roadmap → Closing

Each section follows strict spacing/color/typography rules — see SLIDE-PRINCIPLES.md.

## Design Conventions (Non-Negotiable)

### Typography
- **Headings**: Avant Garde For Salesforce Demi (`--font-display`)
- **Body/Cards**: Salesforce Sans (`--font-body`)
- **Max font-weight**: 700 (Bold) — Salesforce Sans has no 800/900 weights
- **Max-width**: 1200px with 48px padding

### Color
- **80/20 rule**: 80% primary blues, 20% max secondary/accent
- **One accent override per page** — never override primary blues
- **Alternating sections**: Dark hero + light sections

### Icons
- **Narrative pages**: 2D icons only (`assets/icons/2d/`)
- **Campaigns/Events**: 3D icons allowed
- **Never mix 2D + 3D** in the same context

### Logos
- **Use**: Official SVG logos from `assets/logos/`
- **Don't use**: Legacy JPEG logos

### Voice
- Numbered big figures carry narrative
- Em-dashes for voice (`—` not `-`)
- Gating optional via `data-password` attribute on `<body>`

## Deck Building Workflow

**CRITICAL: Read these files FIRST before touching any deck:**

1. `STYLE-GUIDE.md` — Brand rules, voice, copy lengths, persuasion guardrails
2. `SLIDE-PRINCIPLES.md` — Slide design rules, color assignments, icon map
3. `tokens.css` — Design tokens
4. `components.css` — Component patterns
5. Example `.html` files (above table)

**Skipping these will result in incorrect output.** Non-negotiable.

## Common Mistakes (Don't Do This)

- ❌ Using font-weight > 700 (Salesforce Sans maxes at Bold)
- ❌ Using 3D icons in narrative pages (campaigns/events only)
- ❌ Overriding primary blue tokens (only accent colors allowed)
- ❌ Exceeding 20% secondary color usage (breaks 80/20 rule)
- ❌ Using legacy JPEG logos instead of SVG from `assets/logos/`
- ❌ Skipping STYLE-GUIDE.md + SLIDE-PRINCIPLES.md before deck work
- ❌ Mixing 2D and 3D icons in same context
- ❌ Using hyphen `-` instead of em-dash `—` for voice

## Pre-Commit Quality Gates

Before finalizing any page/deck:

- [ ] All headings use `--font-display` (Avant Garde For Salesforce Demi)
- [ ] Body text uses `--font-body` (Salesforce Sans)
- [ ] Max font-weight is 700
- [ ] 2D icons only (no 3D in narrative pages)
- [ ] 80/20 color ratio verified (DevTools)
- [ ] SVG logos used (not legacy JPEGs)
- [ ] Em-dashes `—` used for voice (not hyphens)
- [ ] Responsive design tested (mobile/tablet/desktop)
- [ ] Gate functionality tested if `data-password` used
- [ ] Fonts load correctly (check Network tab)

## Verification

Before reporting any task complete:
1. Open the modified HTML file directly in browser — no build step needed
2. Check all sections render: Nav → Hero → Why Now → Gap → Stack → Beachheads → Scale → Proof → Roadmap → Closing
3. Confirm fonts load (Avant Garde display, Salesforce Sans body) — no fallback rendering
4. Confirm 2D icons only — no 3D icons in narrative pages
5. Validate 80/20 color rule — primary blues dominant, accent color ≤20%

## Relevant Skills

Use these Claude Code skills for workflow automation:

| Skill | When to Use |
|-------|-------------|
| `deckcraft:deck-new` | Scaffold new Reveal.js decks from templates |
| `deckcraft:deck-theme` | Re-theme existing decks (palette, type, animation) |
| `deckcraft:deck-validate` | Validate deck structure and brand compliance |
| `deckcraft:deck-add` | Add new slides to existing decks |
| `deckcraft:deck-serve` | Launch dev server for deck preview |
| `frontend-design:frontend-design` | Create distinctive, production-grade UI components |
| `figma:figma-implement-design` | Implement designs from Figma files |
| `figma:figma-generate-design` | Generate Figma designs from requirements |
| `figma:figma-create-design-system-rules` | Create design system rules in Figma |

## Available Plugins

- **Google Drive** — Export/share decks as PDFs (`mcp__google__gdrive_*`)
- **Miro** — Collaborative whiteboarding for deck planning (`mcp__claude_ai_Miro__*`)
- **Figma** — Design system components and prototypes (`mcp__plugin_figma_figma__*`)

## Assets Loaded by sf-composer

This project's assets are referenced by `sf-composer` — **keep the directory structure stable**. Any changes to `assets/` paths will break external references.

## Troubleshooting

### Fonts Not Loading
- Check `assets/fonts/` contains all Salesforce Sans weights + Avant Garde For Salesforce Demi
- Verify `@font-face` declarations in CSS
- Inspect Network tab for 404s

### Color Ratio Off
- Use DevTools computed styles to audit color usage
- Count total surface area: 80% primary blues, 20% secondary/accent
- Check if primary blues have been overridden (prohibited)

### Icons Not Displaying
- Verify icon path: `assets/icons/2d/` for narrative pages
- Check icon format: SVG preferred, PNG fallback
- Ensure no 3D icons in narrative context

### Gate Not Working
- Confirm `data-password` attribute on `<body>`
- Check `gate.js` is loaded
- Verify localStorage persistence in DevTools → Application

## Sub-Agent Delegation

For large tasks, delegate to sub-agents to preserve context and parallelize work:

- **Large PDFs/documents** requiring extensive reading/analysis
- **Multi-file refactors** or cross-cutting changes
- **Research tasks** (web scraping, API docs, competitor analysis)
- **Thinking/research phases** that would consume significant context before implementation

Use `subagent_type: Explore` for codebase searches, `general-purpose` for research, `Plan` for architecture decisions.
