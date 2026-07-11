# Home

**The JonZone Tracker** is a web application for tracking game progress in **Honkai: Star Rail**, **Reverse: 1999**, **Neverness to Everness**, **Arknights: Endfield**, and **Persona 5: The Phantom X**. It provides character roster management, equipment tracking, build optimization, and party planning — all backed by a Supabase PostgreSQL database and authenticated via Google Sign-In.

- **Source:** [github.com/jchiam/game-tracker](https://github.com/jchiam/game-tracker)

## Supported Games

| Game                                                   | Developer    | Tracker Route            |
| ------------------------------------------------------ | ------------ | ------------------------ |
| [Honkai: Star Rail](https://hsr.hoyoverse.com/)        | HoYoverse    | `/honkai-star-rail`      |
| [Reverse: 1999](https://re1999.bluepoch.com/en/home)   | Bluepoch     | `/reverse-1999`          |
| [Neverness to Everness](https://n2e.hottastudio.com/)  | Hotta Studio | `/neverness-to-everness` |
| [Arknights: Endfield](https://endfield.gryphline.com/) | Hypergryph   | `/arknights-endfield`    |
| [Persona 5: The Phantom X](https://p5x.sega.com/)      | Black Wing Game Studio | `/persona-5-phantom-x` |

## Tech Stack

| Layer          | Technology                      |
| -------------- | ------------------------------- |
| Frontend       | React 19 + TypeScript           |
| Routing        | React Router v7                 |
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
├── components/        # Shared UI components (Navbar, GameSwitcher, etc.)
├── hooks/             # Shared base hooks (useRoster, useParties, usePendingSaves) + per-game hooks
├── pages/
│   ├── SelectionPage.tsx
│   ├── honkai-star-rail/        # HSR tracker
│   ├── reverse-1999/            # R1999 tracker
│   ├── neverness-to-everness/   # N2E tracker
│   ├── arknights-endfield/      # Endfield tracker
│   └── persona-5-phantom-x/     # P5X tracker
├── services/          # Supabase CRUD operations per game
├── data/              # Static TypeScript data (characters, relics, etc.)
├── lib/               # Supabase client, ImageKit utilities, game registry (games.ts)
├── utils/             # Pure utility functions (relic scoring, etc.)
└── types.ts           # Shared TypeScript interfaces
```

Each game tracker follows the same architectural pattern:

1. **Static data** in `src/data/<game>/` — character rosters, relic sets, etc.
2. **Service layer** in `src/services/<game>/` — CRUD operations against Supabase.
3. **Custom hook** in `src/hooks/<game>/` — Manages React state, DB sync, exposes operations. The roster and party hooks delegate their shared lifecycle (load, optimistic add/remove with rollback, debounced saves, search/sort) to the generic `useRoster` and `useParties` base hooks in `src/hooks/`, layering on each game's typed field updaters.
4. **Page component** in `src/pages/<game>/` — Renders UI, passes data to card components.
5. **Card components** in `src/pages/<game>/components/` — Character cards, modals, etc. The Lineups (parties) tab is a thin per-game config adapter over the shared `PartiesView` module in `src/components/parties/`, which owns the party grid, cards, and editor for every game.

Games are registered once in `src/lib/games.ts` — a single registry entry per game supplies the route, the GameSwitcher dropdown entry, and the selection-page card.

## Key Features

- **Lazy-loaded pages** — Game pages are code-split and loaded on demand.
- **Debounced saves** — Changes are batched and saved after 1 second of inactivity, reducing database writes.
- **Row Level Security** — Supabase RLS ensures users can only access their own data.
- **Automated data updates** — Weekly GitHub Actions pull latest character rosters from community data sources.
- **Build scoring** — HSR (relics), N2E (cartridges), and P5X (revelation cards) trackers score equipped gear against user-defined preferences (0–100%), measured against the best legal item the game rules allow.
- **Party management** — Create and name parties of up to 4 characters (P5X uses an 8-slot model: Wonder + 3 personas + 3 phantom thieves + 1 navigator).

## Wiki Pages

- [[Game Trackers]] — Detailed feature breakdown for each game.
- [[Data Architecture]] — Data models, population, authentication, and security.
- [[Development]] — Local setup, testing, CI/CD, and contributing.
