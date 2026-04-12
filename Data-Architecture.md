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

### Supabase Database Schema

All tables are defined via SQL migrations in `supabase/migrations/`.

#### Core Tables

| Table           | Columns                                         | Constraints                |
| --------------- | ----------------------------------------------- | -------------------------- |
| `user_profiles` | `id TEXT PRIMARY KEY`, `updated_at TIMESTAMPTZ` | Keyed to Supabase auth UID |

#### HSR Tables

| Table                             | Columns                                                                                                                               | Constraints                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| `hsr_tracked_characters`          | `id UUID PK`, `profile_id TEXT`, `character_id TEXT`, `level INT`, `traces_attained BOOL`, `is_favorited BOOL`, `build_comments TEXT` | UNIQUE(`profile_id`, `character_id`)   |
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

---

## Data Population

### Static Data

Character/arcanist rosters, relic sets, and reference data are stored as **static TypeScript arrays** in `src/data/<game>/`. These are bundled into the application at build time and serve as the "available" rosters that users can track.

### Automated Data Updates

Weekly GitHub Actions pull updated character data from community sources and regenerate the static data files.

#### HSR Data Update (`update-hsr-data.yml`)

| Aspect       | Detail                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule** | Weekly (Sunday 00:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                                              |
| **Script**   | `scripts/update-hsr-data.mjs`                                                                                                                                                                                                                                                                                                                                                                             |
| **Source**   | [StarRailRes](https://github.com/Mar-7th/StarRailRes) — `characters.json`, `relic_sets.json`, `paths.json`                                                                                                                                                                                                                                                                                                |
| **Process**  | 1. Fetch JSON data from raw GitHub.<br>2. Download character portrait images (WebP) and relic set icons (PNG) to `public/assets/honkai-star-rail/`.<br>3. Regenerate `src/data/honkai-star-rail/characters.ts` and `src/data/honkai-star-rail/relic_sets.ts`.<br>4. Preserve existing character IDs for backward compatibility with existing Supabase records.<br>5. Create a PR if changes are detected. |

#### R1999 Data Update (`update-r1999-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | Weekly (Sunday 00:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                                                                |
| **Script**        | `scripts/update-r1999-data.mjs`                                                                                                                                                                                                                                                                                                                                                                                             |
| **Sources**       | 1. [kornblume](https://github.com/windbow27/kornblume) — arcanist list, rarity, afflatus, image IDs.<br>2. [Reverse: 1999 Fandom Wiki](https://reverse-1999.fandom.com/) — arcanist damage types and full psychube catalogue (list, rarities, images) via MediaWiki batch API.<br>3. [CN ArcanistMap](https://github.com/myssal/Reverse-1999-CN-Asset) — headicon IDs for arcanist mugshots.                                |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — arcanist mugshots, full-art portraits, and psychube icons are uploaded via ImageKit API. Supports reupload modes (`--reupload-all`, `--reupload-mugshots`, `--reupload-full-art`, `--reupload-psychubes`).                                                                                                                                                                               |
| **Process**       | 1. Fetch arcanist list from kornblume; enrich with damage types from Fandom Wiki.<br>2. Download/upload arcanist mugshots and full-art portraits to ImageKit.<br>3. Regenerate `src/data/reverse1999/arcanists.ts`.<br>4. Fetch psychube list (~150 entries) from Fandom Wiki; download/upload psychube icons to ImageKit.<br>5. Regenerate `src/data/reverse1999/psychubes.ts`.<br>6. Create a PR if changes are detected. |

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

| Game                  | Strategy                                                                                                                                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Honkai: Star Rail** | Images served locally from `public/assets/honkai-star-rail/` (downloaded by the data update workflow).                                                                                                                                |
| **Reverse: 1999**     | Arcanist mugshots, full-art portraits, and psychube icons served via **ImageKit** (`src/lib/imagekit.ts`) with on-the-fly transformations (face-centered crops, resizing). Falls back to local paths when ImageKit is not configured. |
