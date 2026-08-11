# Data Architecture

This page covers how data is modeled, populated, and secured in The JonZone Tracker.

---

## Data Models

### TypeScript Types

All shared types are defined in `src/types.ts`.

#### User Profile

```typescript
interface UserProfile {
  id: string; // Supabase auth UID
}
```

#### Honkai: Star Rail

**Tracked Character** — extends the static `Character` definition with user-specific tracking data:

```typescript
interface HsrTrackedCharacter extends Character {
  dbId?: string; // Supabase row ID
  isFavorited: boolean;
  level: number; // 1–80
  tracesAttained: boolean;
  relics: {
    head: EquippedRelic | null;
    hands: EquippedRelic | null;
    body: EquippedRelic | null;
    feet: EquippedRelic | null;
    sphere: EquippedRelic | null;
    rope: EquippedRelic | null;
  };
  buildPreferences: {
    mainStats: {
      body: BuildStat[];
      feet: BuildStat[];
      sphere: BuildStat[];
      rope: BuildStat[];
    };
    subStats: BuildStat[];
    comments?: string;
  };
}
```

**Equipped Relic:**

```typescript
interface EquippedRelic {
  setId: string;
  mainStat: string;
  subStats: SubStat[];
}
```

**Party:**

```typescript
interface HsrParty {
  id: string;
  profileId: string;
  name: string;
  notes: string;
  createdAt: string;
  members: HsrPartyMember[]; // characterId + slotIndex (0–3)
}
```

#### Reverse: 1999

**Tracked Arcanist** — extends the static `Arcanist` definition:

```typescript
interface R1999TrackedArcanist extends Arcanist {
  dbId?: string; // Supabase row ID
  isFavorited: boolean;
  level: number; // 1–60
  portraitLevel: number; // 0–5 (varies by rarity)
  resonanceLevel: number; // 0–15
  euphoriaStage: number; // 0–4 (E0–E4)
  psychubeId: number | null; // equipped psychube
  psychubeLevel: number; // 1–60
  psychubeAmplification: number; // 1–5 (A1–A5)
}
```

#### Neverness to Everness

**Tracked Character** — extends the static `N2ECharacter` definition:

```typescript
interface N2ETrackedCharacter extends N2ECharacter {
  dbId?: string;
  isFavorited: boolean;
  level: number; // 1–90
  awakening: boolean[]; // 6 individual toggle slots
  modulesConfigured: boolean; // Console modules done/not-done flag
  arcId: string | null; // equipped arc ID from catalog
  arcLevel: number;
  arcTier: number; // 1–5 (T1–T5)
  cartridgeRarity: string | null; // 'B' | 'A' | 'S'
  cartridgeLevel: number; // 0–20
  cartridgeMainStat: string | null;
  cartridgeSubStats: string[]; // up to 4 stat types
  cartridgePreferences: {
    mainStats: BuildStat[];
    subStats: BuildStat[];
    comments?: string;
  };
}
```

**Party:**

```typescript
interface N2EParty {
  id: string;
  profileId: string;
  name: string;
  notes: string | null;
  tier: string | null;
  isFavorited: boolean;
  members: N2EPartyMember[]; // characterId + slotIndex (0–3)
  createdAt: string;
}
```

#### Arknights: Endfield

**Tracked Operator** — extends the static `AeOperator` definition:

```typescript
interface AeTrackedOperator extends AeOperator {
  dbId?: string;
  isFavorited: boolean;
  level: number; // 1–90
  phase: number; // 0–5
  skillsMaxed: boolean;
  weaponName: string | null; // display name from ALL_WEAPONS
  weaponLevel: number; // 1–90
  weaponPreferences: string[]; // ordered ALL_WEAPONS ids, highest priority first, no duplicates
}
```

**Party:**

```typescript
interface AeParty {
  id: string;
  profileId: string;
  name: string;
  notes: string | null;
  members: AePartyMember[]; // operatorId + slotIndex (0–3)
  createdAt: string;
}
```

#### Persona 5: The Phantom X

**Tracked Thief** — extends the static `P5xThief` definition:

```typescript
interface P5xTrackedThief extends P5xThief {
  dbId?: string;
  isFavorited: boolean;
  level: number; // 1–80
  awareness: number; // 0–6 (A0–A6 duplicate ranks)
  skillProgress: number; // 0 not started, 1 skills at the Lv8 incense cap, 2 rose-maxed past the gate to Lv10
  mindscapeProgress: number; // 0 not started, 1 Outer half maxed, 2 Inner maxed (Inner gates behind Outer)
  weaponRarity: number; // 2–5 (required, defaults to 2)
  weaponLevel: number; // 1–80
  weaponForge: number; // 0–6
  revelations: {
    sun: EquippedRevelation | null;
    moon: EquippedRevelation | null;
    star: EquippedRevelation | null;
    sky: EquippedRevelation | null;
    space: EquippedRevelation | null;
  };
  revelationPreferences: P5xRevelationPreferences;
}
```

**Equipped Revelation:**

```typescript
interface EquippedRevelation {
  setId: string | null;
  mainStat: string | null;
  subStats: RevelationStat[]; // max 4, each { type, value }
}
```

**Revelation Preferences:**

```typescript
interface P5xRevelationPreferences {
  heavensSetId: string | null;
  spaceSetId: string | null;
  mainStats: {
    moon: StatPreference[];
    star: StatPreference[];
    sky: StatPreference[];
  };
  subStats: StatPreference[];
}
```

**Party:** Uses the shared `Party` / `PartyMember` interfaces. Members have `member_type` (`'thief'`, `'persona'`, or `'navigator'`) and `slot_index` 1–7 (slots 1–3 = personas, 4–6 = active thieves, 7 = navigator). Wonder is implicit (never stored).

### Supabase Database Schema

All tables are defined via SQL migrations in `supabase/migrations/`.

#### Core Tables

| Table           | Columns                                         | Constraints                |
| --------------- | ----------------------------------------------- | -------------------------- |
| `user_profiles` | `id TEXT PRIMARY KEY`, `updated_at TIMESTAMPTZ` | Keyed to Supabase auth UID |

#### HSR Tables

| Table                             | Columns                                                                                                                               | Constraints                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| `hsr_tracked_characters`          | `id UUID PK`, `profile_id TEXT`, `character_id TEXT`, `level INT`, `traces_attained BOOL`, `is_favorited BOOL`, `build_comments TEXT`, `light_cone_id TEXT`, `light_cone_level INT`, `light_cone_superimposition INT` | UNIQUE(`profile_id`, `character_id`)   |
| `hsr_equipped_relics`             | `id UUID PK`, `tracked_character_id UUID FK`, `slot TEXT`, `set_id TEXT`, `main_stat TEXT`                                            | UNIQUE(`tracked_character_id`, `slot`) |
| `hsr_relic_substats`              | `id UUID PK`, `relic_id UUID FK`, `stat_type TEXT`, `stat_value TEXT`                                                                 | —                                      |
| `hsr_build_preference_main_stats` | `id UUID PK`, `tracked_character_id UUID FK`, `slot TEXT`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                    | —                                      |
| `hsr_build_preference_sub_stats`  | `id UUID PK`, `tracked_character_id UUID FK`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                                 | —                                      |
| `hsr_parties`                     | `id UUID PK`, `profile_id TEXT`, `name TEXT`, `notes TEXT`, `created_at TIMESTAMPTZ`                                                  | —                                      |
| `hsr_party_members`               | `id UUID PK`, `party_id UUID FK`, `character_id TEXT`, `slot_index INT` (0–3)                                                         | UNIQUE(`party_id`, `slot_index`)       |

#### R1999 Tables

| Table                     | Columns                                                                                                                                                                                                                         | Constraints                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `r1999_tracked_arcanists` | `id UUID PK`, `profile_id TEXT`, `arcanist_id TEXT`, `level INT`, `portrait_level INT`, `resonance_level INT`, `euphoria_stage INT`, `psychube_id INT`, `psychube_level INT`, `psychube_amplification INT`, `is_favorited BOOL` | UNIQUE(`profile_id`, `arcanist_id`) |

#### N2E Tables

| Table                                 | Columns                                                                                                                                                                                                                                                                                                                                                     | Constraints                          |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| `n2e_tracked_characters`              | `id UUID PK`, `profile_id TEXT`, `character_id TEXT`, `level INT`, `awakening_slots BOOL[6]`, `modules_configured BOOL`, `arc_id TEXT`, `arc_level INT`, `arc_tier INT`, `cartridge_id TEXT`, `cartridge_rarity TEXT`, `cartridge_level INT`, `cartridge_main_stat TEXT`, `cartridge_sub_stats TEXT[]`, `cartridge_comments TEXT`, `cartridge_preference_id TEXT`, `is_favorited BOOL` | UNIQUE(`profile_id`, `character_id`) |
| `n2e_cartridge_preference_main_stats` | `id UUID PK`, `tracked_character_id UUID FK`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                                                                                                                                                                                                                                                       | —                                    |
| `n2e_cartridge_preference_sub_stats`  | `id UUID PK`, `tracked_character_id UUID FK`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                                                                                                                                                                                                                                                       | —                                    |
| `n2e_parties`                         | `id UUID PK`, `profile_id TEXT`, `name TEXT`, `notes TEXT`, `tier TEXT`, `is_favorited BOOL`, `created_at TIMESTAMPTZ`                                                                                                                                                                                                                                      | —                                    |
| `n2e_party_members`                   | `id UUID PK`, `party_id UUID FK`, `character_id TEXT`, `slot_index INT` (0–3)                                                                                                                                                                                                                                                                               | UNIQUE(`party_id`, `slot_index`)     |

#### AE Tables

| Table                   | Columns                                                                                                                                                                                                              | Constraints                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `ae_tracked_operators`  | `id UUID PK`, `profile_id TEXT`, `operator_id TEXT`, `level INT`, `phase INT`, `skills_maxed BOOL`, `weapon_name TEXT`, `weapon_level INT`, `weapon_preferences TEXT[]` (ordered weapon ids), `is_favorited BOOL`    | UNIQUE(`profile_id`, `operator_id`) |
| `ae_parties`            | `id UUID PK`, `profile_id TEXT`, `name TEXT`, `notes TEXT`, `created_at TIMESTAMPTZ`                                                                                                                                  | —                                   |
| `ae_party_members`      | `id UUID PK`, `party_id UUID FK`, `operator_id TEXT`, `slot_index INT` (0–3)                                                                                                                                          | UNIQUE(`party_id`, `slot_index`)    |

`weapon_preferences` is stored as an ordered array column (not a child table) so the ranked list saves atomically in a single column update — sidestepping the non-atomic delete-then-reinsert pattern used by the HSR/N2E stat-chain preference tables.

#### P5X Tables

| Table                          | Columns                                                                                                                                                                                                                                        | Constraints                              |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `p5x_tracked_thieves`          | `id UUID PK`, `profile_id TEXT`, `thief_id TEXT`, `level INT`, `awareness INT`, `skill_progress SMALLINT`, `mindscape_progress SMALLINT`, `weapon_rarity INT NOT NULL DEFAULT 2`, `weapon_level INT`, `weapon_forge INT`, `is_favorited BOOL`, `created_at TIMESTAMPTZ` | UNIQUE(`profile_id`, `thief_id`), CHECK(`skill_progress BETWEEN 0 AND 2`), CHECK(`mindscape_progress BETWEEN 0 AND 2`), CHECK(`weapon_rarity BETWEEN 2 AND 5`) |
| `p5x_revelation_cards`         | `id UUID PK`, `thief_row_id UUID FK`, `slot TEXT`, `set_id TEXT`, `main_stat TEXT`, `sub_stats JSONB`                                                                                                                                          | UNIQUE(`thief_row_id`, `slot`), CHECK(`slot IN ('sun','moon','star','sky','space')`) |
| `p5x_revelation_preferences`   | `id UUID PK`, `thief_row_id UUID FK`, `category TEXT`, `stat TEXT`, `operator TEXT`, `order_index INT`                                                                                                                                          | CHECK(`category IN ('heavens_set','space_set','moon_main','star_main','sky_main','sub_stats')`) |
| `p5x_parties`                  | `id UUID PK`, `profile_id TEXT`, `name TEXT`, `notes TEXT`, `tier TEXT`, `is_favorited BOOL`, `created_at TIMESTAMPTZ`                                                                                                                          | —                                        |
| `p5x_party_members`            | `id UUID PK`, `party_id UUID FK`, `entity_id TEXT`, `slot_index INT` (1–7), `member_type TEXT` (`'thief'`/`'persona'`/`'navigator'`)                                                                                                            | UNIQUE(`party_id`, `slot_index`)         |

P5X parties use an 8-slot model: Wonder (implicit, slot 0, never stored) + 3 persona slots (1–3) + 3 active thief slots (4–6) + 1 navigator slot (7). The `member_type` column discriminates which catalog (`ALL_PERSONAS` vs tracked thieves) the `entity_id` references; `'navigator'` rows reference the `role = 'Navigator'` subset of the thief roster.

`p5x_revelation_cards` stores equipped cards with substats as JSONB (array of `{type, value}`) rather than a separate join table — simpler upsert with no query-independent-substat use case. `p5x_revelation_preferences` follows the same `savePreferenceRows` pattern as HSR build preferences and N2E cartridge preferences (category + stat + operator + order_index rows).

---

## Data Population

### Static Data

Character/arcanist rosters, relic sets, and reference data are stored as **static TypeScript arrays** in `src/data/<game>/`. These are bundled into the application at build time and serve as the "available" rosters that users can track.

### Automated Data Updates

Weekly GitHub Actions pull updated character data from community sources and regenerate the static data files.

#### HSR Data Update (`update-hsr-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | Weekly (Sunday 00:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                             |
| **Script**        | `scripts/update-hsr-data.mjs`                                                                                                                                                                                                                                                                                                                                                            |
| **Source**        | [StarRailRes](https://github.com/Mar-7th/StarRailRes) — `characters.json`, `relic_sets.json`, `paths.json`                                                                                                                                                                                                                                                                               |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — character portraits and relic icons are uploaded via ImageKit API. Supports `--reupload-all` and `--reupload-relics` flags.                                                                                                                                                                                                                           |
| **Process**       | 1. Fetch JSON data from raw GitHub.<br>2. Download character portrait images (WebP) and relic set icons (PNG); upload to ImageKit.<br>3. Regenerate `src/data/honkai-star-rail/characters.ts` and `src/data/honkai-star-rail/relic_sets.ts`.<br>4. Preserve existing character IDs for backward compatibility with existing Supabase records.<br>5. Create a PR if changes are detected. |

#### R1999 Data Update (`update-r1999-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | Weekly (Sunday 00:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                                                                |
| **Script**        | `scripts/update-r1999-data.mjs`                                                                                                                                                                                                                                                                                                                                                                                             |
| **Sources**       | 1. [kornblume](https://github.com/windbow27/kornblume) — arcanist list, rarity, afflatus, image IDs.<br>2. [Reverse: 1999 Fandom Wiki](https://reverse-1999.fandom.com/) — arcanist damage types and full psychube catalogue (list, rarities, images) via MediaWiki batch API.<br>3. [CN ArcanistMap](https://github.com/myssal/Reverse-1999-CN-Asset) — headicon IDs for arcanist mugshots.                                |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — arcanist mugshots, full-art portraits, and psychube icons are uploaded via ImageKit API. Supports reupload modes (`--reupload-all`, `--reupload-mugshots`, `--reupload-full-art`, `--reupload-psychubes`).                                                                                                                                                                               |
| **Process**       | 1. Fetch arcanist list from kornblume; enrich with damage types from Fandom Wiki.<br>2. Download/upload arcanist mugshots and full-art portraits to ImageKit.<br>3. Regenerate `src/data/reverse1999/arcanists.ts`.<br>4. Fetch psychube list (~150 entries) from Fandom Wiki; download/upload psychube icons to ImageKit.<br>5. Regenerate `src/data/reverse1999/psychubes.ts`.<br>6. Create a PR if changes are detected. |

#### N2E Data Update (`update-n2e-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                              |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | Weekly (Sunday 00:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                        |
| **Script**        | `scripts/update-n2e-data.mjs`                                                                                                                                                                                                                                                                                                                                                       |
| **Sources**       | 1. [everness.info GraphQL API](https://everness.info/api/graphql) — esper list, attributes (rarity, element, arc type), arc catalog, cartridge stat types.<br>2. [NTE_Assets](https://github.com/Waifus-Grace/NTE_Assets) — character avatar images (256px PNG) and arc icon images.                                                                                                |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — character avatars and arc icons uploaded via ImageKit API. Supports `--reupload-all` and `--reupload-arcs` flags.                                                                                                                                                                                                                                |
| **Process**       | 1. Fetch esper, arc, and cartridge core data via GraphQL queries.<br>2. Fetch cartridge stat definitions (`mainStatCore`, `subStats` queries).<br>3. Download/upload character avatars and arc icons to ImageKit.<br>4. Regenerate `src/data/neverness-to-everness/characters.ts`, `arcs.ts`, `cartridges.ts`, and `cartridge-stats.ts`.<br>5. Create a PR if changes are detected. |

#### AE Data Update (`update-ae-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Schedule**      | Weekly (Sunday 00:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                       |
| **Script**        | `scripts/update-ae-data.mjs`                                                                                                                                                                                                                                                                                                       |
| **Source**        | [Prydwen](https://www.prydwen.gg/arknights-endfield) — Gatsby page-data JSON endpoints (via the CloudFront origin): operator list with rarity, class, element, weapon; per-operator detail pages for portrait image URLs.                                                                                                          |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — operator portraits (256×256 webp) uploaded via ImageKit API. Supports `--reupload-all` and `--reupload-operators` flags.                                                                                                                                                                        |
| **Process**       | 1. Fetch the operator list page-data (all catalog fields come from the list).<br>2. For operators whose portrait is missing from ImageKit, fetch the detail page-data for the hashed image URL, then download/resize/upload.<br>3. Regenerate `src/data/arknights-endfield/operators.ts`.<br>4. Create a PR if changes are detected. |

#### P5X Data Update (`update-p5x-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | Weekly (Sunday 00:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                       |
| **Script**        | `scripts/update-p5x-data.mjs`                                                                                                                                                                                                                                                                                                                                      |
| **Source**        | [Prydwen](https://www.prydwen.gg/persona-5x) — Gatsby page-data JSON endpoints (via the CloudFront origin): character list with codename, rarity, role, element; per-character detail pages for the Persona name and portrait image URLs.                                                                                                                          |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — thief portraits (256×256 webp) uploaded via ImageKit API. Supports `--reupload-all` and `--reupload-thieves` flags.                                                                                                                                                                                                             |
| **Process**       | 1. Fetch the character list page-data.<br>2. Fetch each character's detail page-data for the Persona name and hashed image URL; download/resize/upload portraits missing from ImageKit.<br>3. Regenerate `src/data/persona-5-phantom-x/thieves.ts`.<br>4. Create a PR if changes are detected.                                                                     |

### User Data (Supabase)

User-specific tracking data (levels, relics, favorites, parties) is persisted in **Supabase PostgreSQL**. The Supabase client (`src/lib/supabase.ts`) is configured with:

- **Auto-refresh tokens** — sessions stay valid without manual re-authentication.
- **Session persistence** in `localStorage` — survives page reloads.
- **10-second request timeout** — prevents hung requests.
- **Cross-tab session detection** — signing in/out in one tab updates all open tabs.

### Data Flow Pattern

```
Static Data (src/data/)
       ↓
User selects characters to track
       ↓
Custom Hook (src/hooks/<game>/)
       ↓
Service Layer (src/services/<game>/) → Supabase CRUD
       ↓
UI renders tracked data
       ↓
Debounced saves batch writes after 1s of inactivity
```

The per-game hooks share their lifecycle through two generic base hooks in `src/hooks/` — `useRoster` (load, optimistic add/remove with rollback, in-flight insert dedup, debounced saves, Fuse search + favorited-first sort) and `useParties` (load, save-then-reload, optimistic delete, favorite toggle with rollback). Each game layers on its own typed field updaters. Those updaters emit a typed camelCase patch (e.g. `R1999ArcanistPatch`, `HsrCharacterPatch`); the service layer owns the camelCase → snake_case column mapping, so DB column names stay a service-private detail and field typos are caught by the type checker.

---

## Authentication & Security

### Authentication Flow

| Step                   | Detail                                                                                                                                  |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Provider**           | Supabase Auth with Google OAuth                                                                                                         |
| **Sign-in**            | `supabase.auth.signInWithOAuth({ provider: 'google', options: { redirectTo } })`                                                        |
| **Sign-out**           | `supabase.auth.signOut()`                                                                                                               |
| **Session management** | `useAuth()` hook monitors `supabase.auth.getSession()` and `onAuthStateChange`                                                          |
| **Auth gate**          | Unauthenticated users see the `AuthGate` component prompting them to sign in                                                            |
| **Redirect flow**      | Clicking a game card on the selection page without being logged in triggers Google sign-in, then redirects to the selected game tracker |

### Row Level Security (RLS)

All database tables have **Row Level Security** policies enforced by Supabase:

- Users can **only access their own data** — all queries are filtered by `profile_id` matching the authenticated user's UID.
- RLS policies are defined on every table (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).

### Security Headers

Content Security Policy and other security headers are configured in `vercel.json`:

| Header                      | Value                                                                            |
| --------------------------- | -------------------------------------------------------------------------------- |
| `Content-Security-Policy`   | `connect-src` restricted to the specific Supabase instance and ImageKit endpoint |
| `X-Content-Type-Options`    | `nosniff`                                                                        |
| `X-Frame-Options`           | `DENY`                                                                           |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload`                                   |
| `Referrer-Policy`           | `strict-origin-when-cross-origin`                                                |
| `frame-src`                 | Restricted to Google accounts for OAuth                                          |

---

## Image Hosting

| Game                      | Strategy                                                                                                                                                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Honkai: Star Rail**     | Character portraits and relic icons served via **ImageKit** (`src/lib/imagekit.ts`). Uploaded by the data update workflow. Falls back to local paths when ImageKit is not configured.                                                 |
| **Reverse: 1999**         | Arcanist mugshots, full-art portraits, and psychube icons served via **ImageKit** (`src/lib/imagekit.ts`) with on-the-fly transformations (face-centered crops, resizing). Falls back to local paths when ImageKit is not configured. |
| **Neverness to Everness** | Character avatars and arc icons served via **ImageKit**. Avatars sourced from [NTE_Assets](https://github.com/Waifus-Grace/NTE_Assets) GitHub repo. Falls back to local paths when ImageKit is not configured.                        |
| **Arknights: Endfield**   | Operator portraits served via **ImageKit**. Sourced from [Prydwen.gg](https://www.prydwen.gg/) and uploaded by the data update workflow (`scripts/update-ae-data.mjs`). Falls back to local paths when ImageKit is not configured.    |
| **Persona 5: The Phantom X** | Thief portraits served via **ImageKit**. Sourced from [Prydwen.gg](https://www.prydwen.gg/) and uploaded by the data update workflow (`scripts/update-p5x-data.mjs`). Falls back to local paths when ImageKit is not configured. |
