# clean-info-dashboard

Agent skill (Codex / Claude Code / Antigravity) for building crisp, block-based, uncluttered offline HTML information dashboards.

## Core Design Standard (v3.1)

- **Clean White & Delicate Borders:** Pure white `#ffffff` canvas and cards with subtle `1px solid rgba(23, 25, 28, .17)` outlines — no dusty gray fills, no flat peach blocks, no Excel-2010 traffic-light clutter.
- **Intentional Depth Alternation:** Flat outlined blocks (no shadow) alternate with foreground floating white cards (`--shadow-float`) to create clear visual hierarchy.
- **Restrained Ambient Mesh Gradients:** Soft, airy background gradients (cool sky/indigo/mint alternating with warm apricot/coral/peach) sit *behind* floating white cards while chart bars stay clean and sharp.
- **Dense Modern Grotesque Typography:** Strictly `500 / 600 / 700` weights (`SF Pro Display/Text`, `Segoe UI Variable Display/Text`, `Bahnschrift`) — zero decorative serifs/italics in headings and zero visually thin weights (`< 500`, including the Windows `Segoe UI 400` trap).
- **Surgical Brevity & Visual-First Storytelling:** 1 short sentence per top-level card, zero decorative caps kickers or noisy metadata rows, visual diagrams (Before/After flows, interactive 10×10 Waffle charts, metric-switching domain bars, proportional mini-bars), with all technical depth tucked cleanly into a right slide-over `<dialog>` drawer.
- **100% Offline & Verified:** Single self-contained `.html` file (`0` external CDN/font requests), syntax-checked with `node --check`, and visually audited via Playwright/Chromium screenshots on desktop (`1440×900`) and mobile (`390×844`).

## Install

Copy this folder into your skills directory:

- **Codex / Antigravity:** `~/.agents/skills/clean-info-dashboard/`
- **Claude Code:** `~/.claude/skills/clean-info-dashboard/`

Or clone directly:

```bash
git clone https://github.com/TakeMyEnerGy13/clean-info-dashboard.git ~/.agents/skills/clean-info-dashboard
```

Full rules and checklist live in [`SKILL.md`](./SKILL.md).
