# Visual Design Reference

Status: written (Session 6). Owner: design. Decisions: D-029, D-050, D-067, D-069. Token IDs: `VD-`. Implemented as CSS variables mapped to the shadcn/ui theme and Tailwind config in `apps/web`.

## 1. Direction

Warm and grounded. The product is named after the reward; the palette is cream, biscuit tan, and a terracotta accent, with sage for success. It should feel like a calm professional's kitchen table, not a game and not a clinic. Nothing shouts; the one saturated color is reserved for the single action that matters on each screen.

## 2. Color tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | #F7F1E6 | #1B1816 | page background |
| `--surface` | #FFFDF9 | #262220 | cards, sheets, tab bar |
| `--surface-2` | #F3EAD9 | #2E2925 | coach note block, soft fills |
| `--surface-3` | #EFE3CF | #36302B | chips, routine strip, number tiles |
| `--border` | #E8DFCF | #3D3631 | hairlines |
| `--ink` | #2B2622 | #F3ECE0 | primary text |
| `--muted` | #7B7168 | #B2A79A | secondary text, labels |
| `--tan` | #D9B88C | #C7A676 | emphasis borders, stage current, numbered badges |
| `--accent` | #C8613D | #E07A55 | primary buttons, active tab, links |
| `--accent-ink` | #FFFFFF | #1B1816 | text on accent |
| `--success` | #7A9B76 | #8FB38A | done states, "came" button, success dots |
| `--warn` | #9A6A2A | #D4A05A | holding / window-closing status text |
| `--danger` | #B5473A | #E0695C | destructive actions only (delete account), never for dog results |
| `--miss` | #D6A693 | #8C5E4E | "didn't" pips (soft, not red) |
| `--focus` | #C8613D at 40% | #E07A55 at 50% | focus ring |

| ID | Rule |
|---|---|
| VD-001 | All text/background pairs meet WCAG AA (4.5:1 body, 3:1 large). `--muted` on `--bg` is the minimum allowed pair; do not lighten it. |
| VD-002 | Red is never used for a dog's result. Misses are `--miss`, holds are `--warn`. |
| VD-003 | One `--accent` action per screen. Secondary actions are ghost (accent outline) or text. |
| VD-004 | Dark mode derives from the same tokens; no separate palette decisions. |

## 3. Typography

- Family: Inter (variable) with system fallback; headings weight 600–700, body 400, labels 600 uppercase with 0.08 em tracking.
- Scale (px / line-height): display 26/1.15 (training path title), h1 20/1.2 (screen titles), h2 16/1.3 (card titles), body 14/1.45, small 12/1.4, label 10/1.3.
- Numbers in tallies and counts use tabular figures.
- Reading level target for all owner-facing text is grade 6–8 (FR-061).

## 4. Shape, space, elevation

- Radii: chips 999 px; buttons 12 px; cards 14–18 px; sheets 22 px top corners; phone-safe insets respected.
- Spacing scale: 4, 8, 12, 16, 24, 32.
- Elevation: none on cards (hairline borders instead); the bottom sheet has one soft shadow; no drop shadows on buttons.
- Borders: 1 px `--border`; emphasis 1.5 px `--tan` (Next up card, tally module).

## 5. Components (shadcn/ui customizations)

| Component | Spec |
|---|---|
| Button primary | `--accent` fill, 12 px radius, 48 px height, 14 px semibold; full width when anchored |
| Button ghost | accent outline 1 px, accent text |
| Chip | 999 px, `--surface-3` fill, 11–12 px; selected: accent outline + accent text (not fill) |
| Segmented control | three equal cells, tan outline, selected tan fill with ink text (feedback Yes/Partly/No) |
| Number row | equal tiles 8 px radius; selected `--success` fill; zero tile selected is `--muted` fill |
| Stepper | − value + in one pill, 26 px visual buttons with a 44 px hit area (NFR-009) |
| Coach note | `--surface-2` block with 3 px `--tan` left rule, 0/10/10/0 radius, label "FROM YOUR COACH" |
| Routine strip | `--surface-3` pill row with an 8 px tan dot |
| Stage dots | equal-width 6 px bars: done `--success`, current `--tan`, locked `--border` |
| Tab bar | 3 items, icon 18 px + 10 px label; active in accent |
| Tally buttons | 56 px tall; "Came" `--success` fill, "Didn't" `--surface-3` |
| Toast | bottom, `--ink` on `--surface`, 3 s |
| Skeleton | `--surface-3` shimmer, reduced-motion safe |

## 6. Iconography and illustration

- Icons: Lucide, 18–20 px, 1.75 px stroke, `--muted` by default.
- Brand mark: a simple biscuit (bone-shaped is fine) in tan on cream; it never has a face and never speaks (D-067, voice is the coaching team).
- No stock photography in the app shell; dog photos only when the owner uploads them (Phase 3).
- Celebrations: a single restrained sage check animation and one emoji allowed in the milestone card copy.

## 7. Motion

- Durations 150–250 ms; easing standard; sheet slides 250 ms.
- Streaming coaching text appears per completed sentence; no per-character typing effect.
- `prefers-reduced-motion`: cross-fades only; no slides, no shimmer.

## 8. Tailwind / shadcn mapping

```
--background: var(--bg)        --foreground: var(--ink)
--card: var(--surface)         --muted: var(--surface-3)  --muted-foreground: var(--muted)
--primary: var(--accent)       --primary-foreground: var(--accent-ink)
--secondary: var(--surface-2)  --accent: var(--tan)
--destructive: var(--danger)   --border: var(--border)    --ring: var(--focus)
--radius: 0.75rem
```

Extend with `success`, `warn`, `miss`, `tan` as named colors. The marketing pages share the tokens.

## 9. Do and don't

- Do let white space and one accent carry hierarchy. Don't add gradients, confetti, or badges with numbers.
- Do use the dog's name in headings. Don't use the owner's name in headings (privacy and tone).
- Do keep the safety footer on every exercise in `--muted`. Don't style it as a warning banner.

---
**Why**: Kit chose "warm and grounded" over playful or clinical. The constraint that produced most of these rules is the audience: an overwhelmed first-time owner on bad days. Hence no red for results, one accent per screen, calm motion, and a brand mark that does not talk.
