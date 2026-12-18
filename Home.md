# Home

**The JonZone Tracker** is a web application for tracking game progress in **Honkai: Star Rail**, **Zenless Zone Zero**, **Reverse: 1999**, **Persona 5: The Phantom X**, **Arknights: Endfield**, **Neverness to Everness**, **Chaos Zero Nightmare**, and **Silver Palace**, plus a **Digimon Virtual Pets** collection tracker. It provides character roster management, equipment tracking, build optimization, party planning, and physical-collection completion — all backed by a Supabase PostgreSQL database and authenticated via Google Sign-In.

- **Source:** [github.com/jchiam/game-tracker](https://github.com/jchiam/game-tracker)

## Supported Games

Trackers come in two **modalities**: _roster_ trackers follow a live-service gacha roster (tracked characters, builds, lineups), and _collection_ trackers follow physical collectibles with ownership state and a completion view. The home page and the game switcher group trackers by modality, in the order below.

| Game                                                   | Developer              | Modality   | Tracker Route            |
| ------------------------------------------------------ | ---------------------- | ---------- | ------------------------ |
| [Honkai: Star Rail](https://hsr.hoyoverse.com/)        | HoYoverse              | Roster     | `/honkai-star-rail`      |
| [Zenless Zone Zero](https://zenless.hoyoverse.com/)    | HoYoverse              | Roster     | `/zenless-zone-zero`     |
| [Reverse: 1999](https://re1999.bluepoch.com/en/home)   | Bluepoch               | Roster     | `/reverse-1999`          |
| [Persona 5: The Phantom X](https://p5x.sega.com/)      | Black Wing Game Studio | Roster     | `/persona-5-phantom-x`   |
| [Arknights: Endfield](https://endfield.gryphline.com/) | Hypergryph             | Roster     | `/arknights-endfield`    |
| [Neverness to Everness](https://n2e.hottastudio.com/)  | Hotta Studio           | Roster     | `/neverness-to-everness` |
| Chaos Zero Nightmare                                   | Super Creative         | Roster     | `/chaos-zero-nightmare`  |
| Silver Palace                                          | Elementa               | Roster     | `/silver-palace`         |
| [Digimon Virtual Pets](https://digimon.net/)           | Bandai                 | Collection | `/digimon`               |

## Tech Stack

| Layer          | Technology                      |
| -------------- | ------------------------------- |
| Frontend       | React 19 + TypeScript           |
| Routing        | React Router v8                 |
| Styling        | Custom CSS (dark theme)         |
| Database       | Supabase (PostgreSQL)           |
| Authentication | Supabase Auth (Google OAuth)    |
| Deployment     | Vercel                          |
| Image Hosting  | ImageKit CDN (all games)        |
| Testing        | Vitest (unit), Playwright (e2e) |
| CI/CD          | GitHub Actions                  |

## Architecture Overview

```
src/
├── components/        # Shared UI components (Navbar, GameSwitcher, RosterPageLayout, LoadingState, ErrorState, etc.)
├── hooks/             # Shared base hooks (useRoster, useParties, useRosterView, usePendingSaves) + per-game hooks
├── pages/
│   ├── SelectionPage.tsx
│   ├── honkai-star-rail/        # HSR tracker
│   ├── zenless-zone-zero/       # ZZZ tracker
│   ├── reverse1999/             # R1999 tracker
│   ├── persona-5-phantom-x/     # P5X tracker
│   ├── arknights-endfield/      # Endfield tracker
│   ├── neverness-to-everness/   # N2E tracker
│   ├── chaos-zero-nightmare/    # CZN tracker
│   ├── silver-palace/           # Silver Palace tracker
│   └── digimon/                 # Digimon Virtual Pets collection tracker
├── services/          # Supabase CRUD operations per game (config adapters over rosterPersistence.ts)
├── data/              # Static TypeScript data (characters, relics, products, etc.)
├── lib/               # Supabase client, ImageKit utilities, game registry (games.ts), modality registry (modalities.ts)
├── config/            # Cross-game tuning values (thresholds.ts: equipment pass grade)
├── utils/             # Pure utility functions (relic / disc / cartridge / revelation scoring, build priority, etc.)
└── types.ts           # Shared TypeScript interfaces
```

Each game tracker follows the same architectural pattern:

1. **Static data** in `src/data/<game>/` — character rosters, relic sets, etc.
2. **Service layer** in `src/services/<game>/` — CRUD operations against Supabase.
3. **Custom hook** in `src/hooks/<game>/` — Manages React state, DB sync, exposes operations. Level and rung caps live beside it in a limits module (`src/hooks/<game>/*Limits.ts`), shared by the hook's clamps, the card's controls, and the game's gap rules. The roster and party hooks delegate their shared lifecycle (load, optimistic add/remove with rollback, debounced saves, search/sort) to the generic `useRoster` and `useParties` base hooks in `src/hooks/`, layering on each game's typed field updaters.
4. **Page component** in `src/pages/<game>/` — Renders UI, passes data to card components. View state (the Roster / second / third view switch, search, sort, filter chips, add-modal, the filtered roster, opening an entity from another view) comes from the shared `useRosterView` hook; the page passes only its game-specific config (sort modes, chip list, placeholders).
5. **Card components** in `src/pages/<game>/components/` — Character cards, modals, etc. The Lineups (parties) tab is a thin per-game config adapter over the shared `PartiesView` module in `src/components/parties/`, which owns the party grid, cards, and editor for every game. The Digimon tracker's second view is a Completion view instead of Lineups. Roster trackers add a third view, **Priority**: the shared `PriorityView` in `src/components/priority/`, configured by each game's gap rules in `src/pages/<game>/priorityGaps.ts`.

Games are registered once in `src/lib/games.ts` — a single registry entry per game supplies the route, the GameSwitcher dropdown entry, the selection-page card, and the tracker modality (`roster` or `collection`, defined in `src/lib/modalities.ts`) that decides which home-page section and switcher group the game appears in.

## Key Features

- **Lazy-loaded pages** — Game pages are code-split and loaded on demand.
- **Debounced saves** — Changes are batched and saved after 1 second of inactivity, reducing database writes.
- **Row Level Security** — Supabase RLS ensures users can only access their own data.
- **Automated data updates** — Weekly GitHub Actions pull latest character rosters from community data sources. Silver Palace and Digimon are the exceptions: their catalogs are generated from curated seeds, by hand.
- **Build scoring** — HSR (relics + ranked light cone preferences), ZZZ (drive discs + ranked W-Engine preferences), CZN (memory fragments + ranked Partner preferences), N2E (cartridges), and P5X (revelation cards) trackers score equipped gear against user-defined preferences (0–100%), measured against the best legal item the game rules allow.
- **Filter chips** — Per-game chips narrow the roster to characters needing work (e.g. P5X Sub-5★ / Venus-gated / Rose-gated, ZZZ Pass-gated, R1999 Resonance · In progress, CZN Partner · Off-build). Chips are declared as data, grouped into facets, edited in a batched **Filters** dialog (Apply / Cancel, with a live match count), and AND-composed by the shared roster view; rare-item gate chips carry the in-game item icon.
- **Projection stability** — Editing a card never evicts or reorders it mid-gesture; a card that stops matching an active filter is held (dimmed, tagged "no longer matches …") until the edit commits.
- **Party management** — Create and name parties of up to 4 characters (ZZZ parties hold 3 agents plus a Bangboo companion; CZN parties hold 3 combatants; Silver Palace parties hold 4 characters; P5X uses an 8-slot model: Wonder + 3 personas + 3 phantom thieves + 1 navigator).
- **Build priority** — Every roster tracker has a **Priority** tab: a read-only to-do list of party members that still have unfinished investment, ordered by their best party tier and then by fewest open gaps. Tapping a row opens that character in the roster with its card expanded for editing. A build score stops counting as unfinished at grade A.
- **Grind Brief** — The roster landing view opens with a **Grind Next** strip: the top three party members with something farmable today, skipping gaps blocked on a missing item.
- **Collection tracking** — The Digimon Virtual Pets tracker follows physical devices per product and variant, with copies per condition, per-device game-progress checklists, and a Completion view.
- **Loading and error states** — Every loading surface uses a shared animated indicator; failed loads and saves render an error surface with a retry action, never an empty roster.

## Wiki Pages

- [[Game Trackers]] — Detailed feature breakdown for each game.
- [[Data Architecture]] — Data models, population, authentication, and security.
- [[Development]] — Local setup, testing, CI/CD, and contributing.
