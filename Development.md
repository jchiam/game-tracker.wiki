# Development

This page covers local development setup, testing, CI/CD pipelines, and contributing guidelines.

---

## Local Setup

### Prerequisites

| Tool    | Version                    |
| ------- | -------------------------- |
| Node.js | v26 LTS (see `.nvmrc`)     |
| npm     | Latest compatible with v26 |

### Installation

```bash
npm install
```

### Environment Variables

Copy `.env.template` to `.env.local` and fill in the required values:

```bash
cp .env.template .env.local
```

| Variable                     | Description                                               |
| ---------------------------- | --------------------------------------------------------- |
| `VITE_SUPABASE_URL`          | Your Supabase project URL                                 |
| `VITE_SUPABASE_ANON_KEY`     | Supabase anon (public) key                                |
| `VITE_IMAGEKIT_URL_ENDPOINT` | (Optional) ImageKit URL endpoint for CDN image resolution |
| `VITE_IMAGEKIT_PUBLIC_KEY`   | (Optional) ImageKit public key                            |

The database schema is managed in the separate [`jonzone-supabase`](https://github.com/jchiam/jonzone-supabase) repo, which owns the Supabase project shared with tcg-tracker and toy-tracker. Schema changes go there; this repo holds no migrations.

### Running the Dev Server

```bash
npm run dev
```

The app will be available at `http://localhost:5173`.

### Building for Production

```bash
npm run build
```

---

## Testing

### Unit Tests

The project uses **Vitest** with **Testing Library** for unit tests.

```bash
# Run all unit tests
npm run test

# Run with coverage
npm run test:coverage
```

Test files are colocated with source code (e.g., `src/utils/relicScoring.test.ts`, `src/hooks/reverse1999/useArcanists.test.ts`).

### E2E Tests

The project uses **Playwright** for end-to-end tests.

```bash
# Run all e2e tests
npx playwright test

# Run with UI
npx playwright test --ui

# Run specific test file
npx playwright test tests/game-switcher.spec.ts
```

E2E test specs are in the `tests/` directory:

| File                            | Coverage                                                         |
| ------------------------------- | ---------------------------------------------------------------- |
| `selection-page.spec.ts`        | Selection page UI, modality sections, game cards, badges, images |
| `game-switcher.spec.ts`         | Switcher visibility, game switching, dropdown behavior           |
| `cross-game-navigation.spec.ts` | Every tracker route via direct URL and via the game switcher     |
| `navigation.spec.ts`            | Brand title navigation between pages                             |
| `n2e-page.spec.ts`              | N2E page title, auth gate, view toggle, switcher, brand link     |
| `design-tokens.spec.ts`         | Typography roles (base / display / data) and no external fonts   |

Playwright is configured in `playwright.config.ts`:

- Base URL: `http://127.0.0.1:5173`
- Browsers: Chromium, Firefox, WebKit (Desktop projects)
- Retries: 2 on CI, 1 locally (absorbs Firefox flake)
- Screenshots on failure
- Trace on first retry

---

## Git Hooks

[Husky](https://typicode.github.io/husky/) manages the local git hooks:

| Hook         | Runs                                                | Purpose                                                    |
| ------------ | --------------------------------------------------- | ---------------------------------------------------------- |
| `pre-commit` | `openspec validate --all`                           | Rejects a commit if any OpenSpec spec or change is invalid |
| `pre-push`   | `format:check`, `lint`, `test`, `build`, `test:e2e` | Gates a push on the full local check suite                 |

---

## CI/CD

All CI/CD pipelines are defined in `.github/workflows/`.

### CI (`ci.yml`)

Triggered on every **push** and **pull request**.

**Jobs** (run in parallel; neither depends on the other):

| Job                | Steps                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **build_and_test** | 1. Checkout code<br>2. Setup Node.js<br>3. Install dependencies (`npm ci`)<br>4. OpenSpec validate + incomplete-task check<br>5. Format check (`npm run format:check`)<br>6. Lint (`npm run lint`)<br>7. CSP verify<br>8. Unit tests with coverage (`npm run test:coverage`) and upload to [Codecov](https://codecov.io/gh/jchiam/game-tracker)<br>9. Build (Vite)<br>10. Security audit (`npm audit`)                     |
| **e2e-tests**      | Runs inside the official `mcr.microsoft.com/playwright` container (browsers and system deps preinstalled — the image tag must match the installed `@playwright/test` version, and a step asserts it).<br>1. Checkout code<br>2. Setup Node.js<br>3. Install dependencies<br>4. Assert image/package version match<br>5. Run Playwright tests (Chromium, Firefox, WebKit; 2 workers)<br>6. Upload Playwright report (always) |

Deployment is not a CI job: Vercel's Git integration deploys on push to `main` independently of these checks.

### Data Update Workflows

| Workflow                | Schedule                  | Purpose                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `update-hsr-data.yml`   | Weekly (Sunday 00:00 UTC) | Pulls latest HSR character, relic set, and light cone data from StarRailRes, downloads images, uploads to ImageKit, regenerates static data files                                                                                                                                                                                                                                                                 |
| `update-r1999-data.yml` | Weekly (Sunday 00:00 UTC) | Pulls latest R1999 arcanist and psychube data from multiple sources (kornblume, Fandom Wiki, CN ArcanistMap), uploads images to ImageKit, regenerates static data files                                                                                                                                                                                                                                           |
| `update-n2e-data.yml`   | Weekly (Sunday 00:00 UTC) | Pulls latest N2E esper, arc, and cartridge stat data from everness.info GraphQL API, downloads images from NTE_Assets GitHub repo, uploads to ImageKit, regenerates static data files                                                                                                                                                                                                                             |
| `update-ae-data.yml`    | Weekly (Sunday 00:00 UTC) | Pulls latest AE operator data from Prydwen.gg, downloads portraits, uploads to ImageKit, regenerates static data files                                                                                                                                                                                                                                                                                            |
| `update-p5x-data.yml`   | Weekly (Sunday 00:00 UTC) | Pulls latest P5X thief and persona data from Prydwen.gg and Mindscape Core eligibility from Lufelnet (a text-scanned JS table — never evaluated; KR table as a heads-up only), downloads portraits, uploads to ImageKit, regenerates static data files; the auto-PR lists newly flagged Mindscape Core Thieves                                                                                                                                                                                                                                                                                  |
| `update-zzz-data.yml`   | Weekly (Sunday 01:00 UTC) | Pulls latest ZZZ agent, drive disc suit, and W-Engine data from the Enka.Network store, Bangboo data from the HoyoLab wiki API (reconciled against the ZZZ Fandom wiki), downloads icons, uploads to ImageKit, regenerates static data files                                                                                                                                                                      |
| `update-czn-data.yml`   | Weekly (Sunday 02:00 UTC) | Pulls the latest CZN combatant and Partner lists, taxonomy, portraits, and face icons from CZN Meta Decks (the game's own unit catalogs; unreleased Partners withheld by `scripts/seeds/czn-partner-holds.json`) and Memory Fragment set data from Prydwen.gg's CloudFront origin (a regex-parsed webpack chunk — never evaluated), merges the hand-curated overlay seeds in `scripts/seeds/czn-*.json`, uploads portraits, face crops, and icons to ImageKit, regenerates static data files; the auto-PR lists every added unit |
| `update-dgm-data.yml`   | Manual dispatch only      | Regenerates the Digimon product catalog from the curated seed `scripts/seeds/dgm-products.json` and the per-product progress guides in `scripts/seeds/dgm-guides/`, resolving variant images through the Wikimon API and uploading them to ImageKit. No upstream to poll — the seed is edited by hand; `node scripts/update-dgm-data.mjs --sync-wikimon` prints a drift report against Wikimon and writes nothing |

Silver Palace has no data workflow: its catalogs are generated from the curated seeds `scripts/seeds/sp-characters.json` and `sp-motives.json` by running `node scripts/update-sp-data.mjs` by hand (see [Data Architecture](Data-Architecture#silver-palace-data-update-no-workflow)).

All data update workflows:

- Can be manually triggered via `workflow_dispatch`.
- Create a pull request if changes are detected.
- Run with `contents: write` permissions to commit changes.
- Share their plumbing (env loading, ImageKit init / exists / upload, `--reupload-*` flags, catalog diffing) through `scripts/lib/pipeline.mjs`; each script keeps only its game-specific fetching and codegen.
- Gate item icons (P5X, ZZZ) go through `scripts/lib/item-icons.mjs` (render, `/assets/{game}/items/{id}.webp` path, warn-only upload, `--reupload-items`). Each game's icon table (`scripts/lib/<game>-items.mjs`) must match the app's `src/pages/<game>/gateItems.ts`; `scripts/lib/gate-items.contract.test.mjs` keeps the two in step.

### Dependabot

Configured for automated dependency updates (`dependabot.yml`):

- Checks for updates to npm dependencies on a weekly schedule.

### CodeQL

GitHub's CodeQL scanning is enabled for security analysis of the codebase.

---

## Project Structure

```
.github/workflows/     # CI/CD pipelines
public/                # Static assets (images, favicon)
scripts/               # Data update scripts (update-{hsr,zzz,r1999,p5x,ae,n2e,czn,sp,dgm}-data.mjs), shared pipeline (lib/pipeline.mjs), overlay seeds for P5X / CZN + curated Silver Palace seeds + curated Digimon seed + guides (seeds/)
src/
├── components/        # Shared UI components
├── hooks/             # React hooks (auth, debounced saves, per-game)
├── pages/             # Route page components
├── services/          # Supabase CRUD operations
├── data/              # Static TypeScript data
├── lib/               # Supabase client, ImageKit utilities
├── utils/             # Pure utility functions
├── types.ts           # Shared TypeScript interfaces
└── App.tsx            # Router and app root
tests/                 # Playwright e2e test specs
```

---

## Contributing

1. **Fork** the repository.
2. **Create a branch** for your feature or fix.
3. **Make your changes** and ensure all checks pass:
   ```bash
   npm run format     # Fix formatting
   npm run lint       # Run ESLint
   npm run typecheck  # TypeScript type checking
   npm test           # Unit tests
   npx playwright test  # E2E tests
   npm run build      # Production build
   ```
4. **Open a pull request** with a clear description of your changes.

### Code Conventions

- **Prettier** for code formatting (enforced by CI).
- **ESLint** for code quality (enforced by CI).
- **TypeScript** strict mode enabled.
- **Conventional Commits** style for commit messages (e.g., `fix:`, `docs:`, `ci:`, `feat:`).
