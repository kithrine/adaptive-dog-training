# Wireframes and Layouts

Status: written (Session 6). The chosen layouts from the brainstorm, as annotated boxes, with links to the standalone HTML mockups in `mockups/` (open in any browser). Decisions D-060 to D-064.

## Grid and sizing

- Phone-first: design width 360–390 px; content gutter 16 px; cards radius 16–18 px; bottom tab bar 56 px plus safe area.
- Tablet and desktop (the app, not admin): center a 480 px column; no multi-column layouts in MVP.
- Admin: desktop layout, two panes (editor 60% / preview 40%), minimum 1024 px.
- Vertical rhythm: 4 pt base; section spacing 12–16 px; card padding 12–14 px.
- Primary actions are full-width buttons anchored to the bottom of their surface.

## Today (chosen: coach note + Next up, `mockups/02-today-v2-chosen.html`)

```
┌──────────────────────────────┐
│ Today for Bailey             │  header: title, date · total minutes
│ Tue, Dec 22 · about 10 min   │
├──────────────────────────────┤
│ ▍FROM YOUR COACH             │  coach note block (1–3 sentences, day-level)
│ ▍Yesterday's recall was …    │
├──────────────────────────────┤
│ ● Potty routine · every 90m  │  routine strip (compact, no Start)
├──────────────────────────────┤
│ NEXT UP                      │  hero card, 1.5 px tan border
│ Recall                       │
│ Stage 2 · Mid indoor · 4 min │
│ [     Start session      ]   │  primary button
├──────────────────────────────┤
│ THEN                         │
│ ○ Sit            Getting… 3m │  rows: circle, name, stage, minutes
│ ○ Leash walking  Equip…   3m │  overflow → Skip
│ 🔒 Trick: Touch   (Premium)  │  locked row on free tier
├──────────────────────────────┤
│   Today   ·  Progress ·  Bailey   │  tab bar
└──────────────────────────────┘
```

Rejected: equal session cards (no "what first"), checklist-only (small targets). Options shown in `mockups/01-today-options.html`.

## Exercise (chosen: Do-it view with opt-in tally, `mockups/03-exercise-options.html` option B)

```
┌──────────────────────────────┐
│ ‹  Today · Session 1 of 3    │
│ Recall · Mid indoor          │
│ Stage 2 · about 4 min        │
│ [10 ft] [10 reps] [None]     │  pinned param tiles
│ ┌Setup┐┌Do it┐┌Trouble?┐     │  tabs
│ ┌──────────────────────────┐ │
│ │ EACH REP                 │ │  instruction card (2–4 sentences + tip)
│ │ Stand about 10 ft away…  │ │
│ └──────────────────────────┘ │
│ ┌ Tally as I go  (switch) ─┐ │  tally module (only when switch on)
│ │ 6 came · 1 missed  7/10  │ │
│ │ [  Came  ] [  Didn't  ]  │ │  56 px buttons
│ │ ▮▮▯▮▮▮▮▯▯▯               │ │  pips
│ └──────────────────────────┘ │
│ 2:40 elapsed · end on a win  │
│ [     Finish session     ]   │  sticky
│ Stop if Bailey seems scared… │  safety footer
└──────────────────────────────┘
```

## Feedback sheet (chosen: three states + Partly/No variants, `mockups/04-…`, `mockups/05-…`)

```
Yes                         Partly                        No
┌─ How did it go? ─────┐    ┌─ How did it go? ─────┐     ┌─ How did it go? ─────┐
│ [Yes][Partly][No]    │    │ [Yes][Partly][No]    │     │ [Yes][Partly][No]    │
│ Out of 10, how many? │    │ Reps you got │ Came  │     │ Reps managed, if any │
│ [5][6][7][8][9][10]  │    │  −  6  +     │ − 3 + │     │ [0][1][2][3][4][5+]  │
│ (or: From your tally │    │ ┌ What happened? ──┐ │     │ ┌ What got in the way?│
│  8 of 10 · Adjust)   │    │ │ chips… textarea  │ │     │ │ chips… textarea    │
│ Too hard·Right·Easy  │    │ └──────────────────┘ │     │ └────────────────────┘
│ Anything to add? (…) │    │ Too hard·Right·Easy  │     │ [       Done        ] │
│ [       Done       ] │    │ [       Done       ] │     └──────────────────────┘
└──────────────────────┘    └──────────────────────┘
          ↓ Done (all three)
┌─ FROM YOUR COACH ────────────┐
│ 8 of 10 at 10 feet. …        │  streams in three parts
│ The two misses were …        │
│ One more session like this…  │
│ Quick one: right away or…    │  optional follow-up chips
│ [Right away][Hesitated][Mixed]│
│ [     Back to Today      ]   │
└──────────────────────────────┘
```

## Training Path (chosen: structured, `mockups/06-training-path-options.html` option A)

```
┌──────────────────────────────┐
│ YOUR TRAINING PATH           │
│ Here's how we'll start       │
│ with Bailey                  │
│ (12 weeks)(Lab)(First-time)… │  fact chips
│ ┌ STARTING WITH ───────────┐ │
│ │ ① Potty training  – why  │ │
│ │ ② Recall          – why  │ │
│ │ ③ Socialization   – why  │ │
│ └──────────────────────────┘ │
│ ┌ COMING SOON ─────────────┐ │
│ │ Leash walking and Sit …  │ │
│ └──────────────────────────┘ │
│ Daily commitment  ~20 min    │
│ Stage        Puppy foundations│
│ ▍Rather than everything at…  │  strategy note
│ [       Begin Day 1      ]   │
└──────────────────────────────┘
```

## Progress (chosen: skill cards, `mockups/07-progress-options.html` option A)

```
┌──────────────────────────────┐
│ Bailey's progress            │
│ Week 3 · Puppy foundations   │
│ [11 sessions][5 streak][1 ↑] │  this-week strip (small)
│ WORKING ON                   │
│ ┌ Recall    Stage 2 of 5 ───┐│
│ │ ▮▮▯▯▯  Progressing well.  ││  dots + status sentence
│ └───────────────────────────┘│
│ ┌ Potty     Stage 2 of 4 ───┐│
│ │ ▮▮▯▯  On schedule. Stage 3││
│ │ unlocks as bladder matures││
│ └───────────────────────────┘│
│ COMING SOON                  │
│ Leash walking · joins when … │
│ See session journal ›        │
└──────────────────────────────┘
```

## Not mocked (specified in `wireframe-spec.md` only)

Onboarding question and safety screens, Create account, Skill detail, Journal, {Dog} tab, Paywall, Subscription, Install prompt, Escalation screens, Admin. These follow the same tokens and component set; none of them had a layout question worth a mockup.

---
**Why**: Mockups were used only where seeing beat describing (the four core surfaces and Progress). Each chosen layout is recorded here as boxes so the decision survives even if the HTML files are not opened, and the rejected options are kept in `mockups/` so the reasoning is auditable.
