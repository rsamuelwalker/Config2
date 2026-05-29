# Config: The Musical 🎭

> A note-perfect parody of the Figma Config 2026 conference website — rebuilt as a Broadway playbill, stuffed with musical puns, and shipped as a React app.

---

## What is this?

**Config: The Musical** is a loving, joke-dense recreation of [config.figma.com](https://config.figma.com) reimagined as if Figma's annual design conference were actually a Broadway production. Every section of the real site has been faithfully replicated in layout and structure, then completely rewritten with music-industry copy: song titles masquerading as session names, album names doubling as sponsor tiers, headliners billed like concert acts, and a scrolling ticker Navbar that reads like the marquee outside a West End theatre.

It is a parody. It is a tribute. It is, structurally, a pretty solid Config clone.

---

## Sections

| Component | Real Config equivalent | The bit |
|---|---|---|
| `Navbar` | Top navigation + registration CTA | Scrolling ticker marquee of musical puns |
| `Hero` | CONFIG wordmark + date/location | Chunky colorful CONFIG wordmark, "the musical" in Aguafina Script, four musical-themed tile cards |
| `Headliners` | Keynote speakers | Concert headliners billed with album credits |
| `Setlist` | Schedule / sessions | A literal setlist with track numbers |
| `Commons` | Community / unconference area | Recast as backstage green room |
| `WatchParty` | Remote viewing info | "Listen along" stream party |
| `Sponsors` | Sponsor logos grid | Record label tier naming (Platinum Record, Gold Record, B-side, …) |
| `Footer` | Links + legal | Tour dates footer with encore copy |

---

## Design

- **Theme:** Dark mode — near-black background (`#0A0A0A`), with electric yellow, hot pink, and electric blue accents
- **Wordmark:** Custom `ConfigMark` SVG component replicating the chunky, multi-color CONFIG letterform
- **Typography:**
  - `Figma Sans VF` — primary headings and body (variable font, regular weight)
  - `Aguafina Script` — "the musical" logotype treatment
  - `Space Mono` — labels, metadata, and pill tags
- **Motion:** Scrolling ticker in the Navbar; hover states on tile cards
- **Layout:** Matches the column grid and section rhythm of the real Config 2026 site

---

## Tech stack

- **React** (via Figma Make / Vite)
- **Tailwind CSS v4**
- **TypeScript**
- No backend — fully static, all copy is baked in

---

## Running locally

```bash
pnpm install
pnpm dev
```

The Vite dev server starts on `localhost:5173`.

---

## Why does this exist?

Config is one of the best-produced conference websites in the design world. Rebuilding it section-by-section — while keeping every layout decision intact — turns out to be a surprisingly good way to study how it's constructed. The musical theming is the excuse; the structural reverse-engineering is the actual project.

---

*"The show must go on, and so must the design system."*
