# Development

This page covers local development setup, testing, CI/CD pipelines, and contributing guidelines.

---

## Local Setup

### Prerequisites

| Tool    | Version                    |
| ------- | -------------------------- |
| Node.js | v24 LTS (see `.nvmrc`)     |
| npm     | Latest compatible with v24 |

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

| File                     | Coverage                                               |
| ------------------------ | ------------------------------------------------------ |
| `selection-page.spec.ts` | Selection page UI, game cards, badges, images          |
| `game-switcher.spec.ts`  | Switcher visibility, game switching, dropdown behavior |
| `navigation.spec.ts`     | Brand title navigation between pages                   |

Playwright is configured in `playwright.config.ts`:

- Base URL: `http://127.0.0.1:5173`
- Browsers: Chromium, Firefox, WebKit (Desktop projects)
- Retries: 2 on CI, 1 locally (absorbs Firefox flake)
- Screenshots on failure
- Trace on first retry

---

## Git Hooks

[Husky](https://typicode.github.io/husky/) manages the local git hooks:

| Hook         | Runs                                                              | Purpose                                                  |
| ------------ | ---------------------------------------------------------------- | -------------------------------------------------------- |
| `pre-commit` | `openspec validate --all`                                        | Rejects a commit if any OpenSpec spec or change is invalid |
| `pre-push`   | `format:check`, `lint`, `test`, `build`, `test:e2e`              | Gates a push on the full local check suite               |

---

## CI/CD

All CI/CD pipelines are defined in `.github/workflows/`.

### CI (`ci.yml`)

Triggered on every **push** and **pull request**.

**Jobs:**

| Job                | Steps                                                                                                                                                                                                                                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **build_and_test** | 1. Checkout code<br>2. Setup Node.js<br>3. Install dependencies (`npm ci`)<br>4. Format check (`npm run format:check`)<br>5. Lint (`npm run lint`)<br>6. Unit tests (Vitest)<br>7. Build (Vite)<br>8. Security audit (`npm audit`)<br>9. OpenSpec check (fails if any active change has incomplete tasks) |
| **e2e-tests**      | 1. Checkout code<br>2. Setup Node.js<br>3. Install dependencies<br>4. Install Playwright browsers<br>5. Run Playwright tests (headless Chrome)<br>6. Upload Playwright report (always)                                                                                                                    |
| **deploy**         | Deploys to Vercel via `vercel` CLI (only on push to main, after e2e tests pass)                                                                                                                                                                                                                           |

### Code Coverage (`codecov.yml`)

Triggered on **push and pull requests** to **main**. Runs Vitest with coverage and uploads results to [Codecov](https://codecov.io/gh/jchiam/game-tracker).

### Data Update Workflows

| Workflow                | Schedule                  | Purpose                                                                                                                                                                               |
| ----------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `update-hsr-data.yml`   | Weekly (Sunday 00:00 UTC) | Pulls latest HSR character, relic set, and light cone data from StarRailRes, downloads images, uploads to ImageKit, regenerates static data files                                     |
| `update-r1999-data.yml` | Weekly (Sunday 00:00 UTC) | Pulls latest R1999 arcanist and psychube data from multiple sources (kornblume, Fandom Wiki, CN ArcanistMap), uploads images to ImageKit, regenerates static data files               |
| `update-n2e-data.yml`   | Weekly (Sunday 00:00 UTC) | Pulls latest N2E esper, arc, and cartridge stat data from everness.info GraphQL API, downloads images from NTE_Assets GitHub repo, uploads to ImageKit, regenerates static data files |
| `update-ae-data.yml`    | Weekly (Sunday 00:00 UTC) | Pulls latest AE operator data from Prydwen.gg, downloads portraits, uploads to ImageKit, regenerates static data files                                                                |
| `update-p5x-data.yml`   | Weekly (Sunday 00:00 UTC) | Pulls latest P5X thief and persona data from Prydwen.gg, downloads portraits, uploads to ImageKit, regenerates static data files                                                      |

All data update workflows:

- Can be manually triggered via `workflow_dispatch`.
- Create a pull request if changes are detected.
- Run with `contents: write` permissions to commit changes.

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
scripts/               # Data update scripts (update-hsr-data.mjs, update-r1999-data.mjs, update-n2e-data.mjs, update-ae-data.mjs, update-p5x-data.mjs)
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
supabase/migrations/   # Database schema migrations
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
