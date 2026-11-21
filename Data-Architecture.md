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
  useAltPortrait: boolean; // cosmetic: alternate-gender portrait (Trailblazer path forms only)
  lightConeId: string | null; // catalog id of equipped Light Cone (from light_cones.ts)
  lightConeLevel: number; // 1–80
  lightConeSuperimposition: number; // 1–5 (S1–S5)
  lightConePreferences: string[]; // ordered ALL_LIGHT_CONES ids, highest priority first, no duplicates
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
      body: StatPreference[];
      feet: StatPreference[];
      sphere: StatPreference[];
      rope: StatPreference[];
    };
    subStats: StatPreference[];
    relicSetId?: string | null; // preferred 4-piece relic set (single choice)
    planarSetId?: string | null; // preferred 2-piece planar ornament set (single choice)
    comments?: string;
  };
}
```

`lightConePreferences` is a pure ranking (index 0 = first choice) with no comparison operators, so it is stored as an ordered `TEXT[]` column on the character row — the same shape as AE `weaponPreferences` — rather than as preference rows. `useAltPortrait` is display-only: `false` renders the default portrait (Stelle), `true` the alternate (Caelus).

**Equipped Relic:**

```typescript
interface EquippedRelic {
  setId: string | null;
  mainStat: string | null;
  subStats: string[]; // stat types only — numeric values are not tracked
}
```

**Stat Preference** — one entry in any build/cartridge/disc/revelation preference chain (shared across HSR, N2E, ZZZ, P5X):

```typescript
interface StatPreference {
  stat: string;
  operator: string | null; // '>' | '>=' | 'OR' | null (last entry)
  orderIndex: number;
}
```

**Party:** HSR uses the shared `Party` / `PartyMember` interfaces (every roster-modality game does; the per-game member column name — `character_id`, `operator_id`, `agent_id` — is mapped at the party-persistence seam):

```typescript
interface PartyMember {
  entityId: string; // catalog id of the tracked entity
  slotIndex: number; // 0-based; 0–3 for 4-slot games, 0–2 for ZZZ
}

interface Party {
  id: string;
  profileId: string;
  name: string;
  notes: string | null;
  tier?: string | null;
  isFavorited?: boolean;
  companionId?: string | null; // party-level Companion Slot pick (ZZZ Bangboo) — one column, never a member row
  members: PartyMember[];
  createdAt: string;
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
    mainStats: StatPreference[];
    subStats: StatPreference[];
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

#### Zenless Zone Zero

**Tracked Agent** — extends the static `ZzzAgent` definition:

```typescript
interface ZzzTrackedAgent extends ZzzAgent {
  dbId?: string;
  isFavorited: boolean;
  level: number; // 1–60
  mindscape: number; // 0–6 (Mindscape Cinema dupe rank, shown M0–M6)
  coreSkill: number; // 0–6: 0 unenhanced, 1–6 shown as the A→F letter rungs
  skillProgress: number; // 0 not started, 1 all five combat skills at the base Lv. 11 cap, 2 Pass-maxed to Lv. 12
  discs: Record<ZzzDiscSlot, ZzzEquippedDisc | null>; // slots 1–6; null = empty slot
  buildPreferences: ZzzDiscBuildPreferences;
  wEngineId: string | null; // catalog id of equipped W-Engine (from wengines.ts)
  wEngineLevel: number; // 0–60 (engines start at level 0)
  wEnginePhase: number; // 1–5 (P1–P5)
  wEnginePreferences: string[]; // ordered ALL_ZZZ_WENGINES ids, highest priority first, no duplicates
}
```

`skillProgress` is a single ordered aggregate (the P5X shape): per-skill levels are not tracked, and the Mindscape 3/5 bonus that pushes skills past the base cap is derived from `mindscape`, never entered. The W-Engine fields replay the HSR Light Cone shape — equipped engine as parent columns plus an atomic `TEXT[]` ranking.

**Equipped Drive Disc:**

```typescript
type ZzzDiscSlot = 1 | 2 | 3 | 4 | 5 | 6; // 1–3 fixed main stats, 4–6 variable

interface ZzzEquippedDisc {
  suitId: string | null;
  mainStat: string | null;
  subStats: string[]; // stat types only (HSR precedent)
}
```

**Disc Build Preferences:**

```typescript
interface ZzzDiscBuildPreferences {
  mainStats: {
    4: StatPreference[];
    5: StatPreference[];
    6: StatPreference[];
  };
  subStats: StatPreference[];
  discSuit4Id?: string | null; // preferred 4-piece suit (single choice)
  discSuit2Id?: string | null; // preferred 2-piece suit — may equal discSuit4Id (6pc of one suit)
  comments?: string;
}
```

**Party:** Uses the shared `Party` / `PartyMember` interfaces with 3-agent squads (`slotIndex` 0–2). `companionId` carries the party's Bangboo pick — a static-catalog id stored as one nullable column on the party row, never a member row.

#### Chaos Zero Nightmare

**Tracked Combatant** — extends the static `CznCombatant` definition:

```typescript
interface CznTrackedCombatant extends CznCombatant {
  dbId?: string;
  isFavorited: boolean;
  level: number; // 1–62 (base cap 60 + 2 from Unconscious Awakening; per-combatant cap is not tracked)
  ego: number; // 0–6 Manifest Ego rank (dupe unlocks), shown as T0–T6
  potentialAttained: boolean; // whole Potential tree unlocked (HSR traces shape); nodes are not tracked
  partnerId: string | null; // catalog id of the equipped Partner (from partners.ts) — kebab slug of its name
  partnerLevel: number; // 1–60
  partnerEgo: number; // 0–4 Partner Manifest Ego rank, shown as T0–T4
  partnerPreferences: string[]; // ordered ALL_CZN_PARTNERS ids, highest priority first, no duplicates
  fragments: Record<CznFragmentSlot, CznEquippedFragment | null>; // slots 1–6; null = empty slot
  fragmentPreferences: CznFragmentBuildPreferences;
}
```

The **Partner** is the weapon analog, tracked the way R1999 tracks a Psychube — as columns on the combatant row — plus an atomic `TEXT[]` ranking in the AE weapon-preferences shape. A Partner's passive is active only while its class equals the combatant's, so the picker and the preference options are scoped to same-class Partners (an equipped off-class Partner stays listed so a stored value is never invisible).

**Equipped Memory Fragment:**

```typescript
type CznFragmentSlot = 1 | 2 | 3 | 4 | 5 | 6; // 1–3 fixed main stats, 4–6 variable

interface CznEquippedFragment {
  setId: string | null; // ALL_CZN_FRAGMENT_SETS id (kebab slug of the set name)
  mainStat: string | null;
  subStats: string[]; // stat names only (ZZZ Drive Disc precedent)
}
```

**Fragment Build Preferences:**

```typescript
interface CznFragmentBuildPreferences {
  mainStats: {
    4: StatPreference[];
    5: StatPreference[];
    6: StatPreference[];
  };
  subStats: StatPreference[];
  targetSetIds: string[]; // target-set composition: ordered Set ids, no duplicates, pieces summing to at most 6; order is display only
  comments?: string;
}
```

Unlike the ZZZ 4-piece / 2-piece suit picks, the target is one ordered **composition**: a Memory Fragment Set is either a 2-piece or a 4-piece set (never both), so any list whose piece counts sum to at most 6 is a legal six-slot target — `4+2`, `2+2+2`, `4`, `2+2`, or `2`. It is persisted as `target_set` preference rows (one row per Set, `stat` = Set id, no operator, `order_index` = position), not as parent columns.

**Party:** Uses the shared `Party` / `PartyMember` interfaces with 3-combatant teams (`slotIndex` 0–2). Parties carry `tier` and `isFavorited`; there is no companion slot.

#### Digimon Virtual Pets

The first **collection-modality** tracker: the tracked entity is a physical **product** (one release), its colourways and regional editions are **variants**, and per-variant state is a count of physical **copies** per **condition**. There are no parties or equipment; the second view is a Completion view.

**Tracked Product** — extends the static `DgmProduct` definition (`id`, `name`, `line`, `series`, `releaseYear`, `variants: DgmVariant[]`, optional `guide: DgmProgressGuide`):

```typescript
interface DgmTrackedProduct extends DgmProduct {
  dbId?: string;
  isFavorited: boolean;
  notes: string;
  progress: string[]; // checked progress-guide item ids (`{trackId}:{slug}`)
  variantState: Record<string, DgmTrackedVariant>; // keyed by variant id; a missing key = no copies, not wishlisted
}
```

**Tracked Variant, copies and condition:**

```typescript
type DgmCondition = 'sealed' | 'boxed' | 'loose'; // sealed = never opened (not playable); boxed = opened, box kept; loose = device only
type DgmCopyCounts = Record<DgmCondition, number>;

interface DgmTrackedVariant {
  wishlist: boolean; // independent of ownership — a variant can be owned and still wanted
  copies: DgmCopyCounts;
}

type DgmOwnership = 'owned' | 'wishlist' | 'interested'; // derived, never stored
```

Copies have no identity (no acquired date, price, or serial) — only a count per condition. **Ownership** is derived from variant state at read time: `owned` when any variant holds a copy, else `wishlist` when any variant is wishlisted, else `interested` (tracked, nothing set). A product is **playable** when some variant holds an opened copy (`boxed + loose > 0`); playability, not ownership, gates **game progress** — the `progress` array of checked guide items, rewritten whole on every toggle.

**Progress Guide** (static, part of the catalog): `DgmProgressGuide` = `overall` formula (`'track-mean'` | `'item-weighted'`) + ordered tracks → groups → items (`id`, `label`, optional `hint`, optional `requires: string[]` — checking an item pulls in its prerequisites transitively, unchecking drops its dependents).

### Supabase Database Schema

All tables are defined via SQL migrations in `supabase/migrations/`.

#### Core Tables

| Table           | Columns                                         | Constraints                |
| --------------- | ----------------------------------------------- | -------------------------- |
| `user_profiles` | `id TEXT PRIMARY KEY`, `updated_at TIMESTAMPTZ` | Keyed to Supabase auth UID |

The `user_profiles` row every tracked-entity FK points at is **provisioned server-side, never by the client**: the `on_auth_user_created` trigger (`AFTER INSERT ON auth.users`, calling the `SECURITY DEFINER` function `public.handle_new_user()`) inserts `user_profiles (id)` with `ON CONFLICT DO NOTHING` at sign-up, and the migration that introduced it backfilled a row for every pre-existing `auth.users` entry. The roster insert path is therefore a single insert — it no longer upserts the profile first.

#### HSR Tables

| Table                             | Columns                                                                                                                               | Constraints                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| `hsr_tracked_characters`          | `id UUID PK`, `profile_id TEXT`, `character_id TEXT`, `level INT`, `traces_attained BOOL`, `use_alt_portrait BOOL NOT NULL DEFAULT false`, `is_favorited BOOL`, `build_comments TEXT`, `relic_set_id TEXT`, `planar_set_id TEXT`, `light_cone_id TEXT`, `light_cone_level INT`, `light_cone_superimposition INT`, `light_cone_preferences TEXT[] NOT NULL DEFAULT '{}'` (ordered Light Cone ids) | UNIQUE(`profile_id`, `character_id`)   |
| `hsr_equipped_relics`             | `id UUID PK`, `tracked_character_id UUID FK`, `slot TEXT`, `set_id TEXT`, `main_stat TEXT`                                            | UNIQUE(`tracked_character_id`, `slot`) |
| `hsr_relic_substats`              | `id UUID PK`, `relic_id UUID FK`, `stat_type TEXT`                                                                                    | Index `idx_hsr_relic_substats_relic_id` on `relic_id` |
| `hsr_build_preference_main_stats` | `id UUID PK`, `tracked_character_id UUID FK`, `slot TEXT`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                    | —                                      |
| `hsr_build_preference_sub_stats`  | `id UUID PK`, `tracked_character_id UUID FK`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                                 | —                                      |
| `hsr_parties`                     | `id UUID PK`, `profile_id TEXT`, `name TEXT`, `notes TEXT`, `tier TEXT`, `is_favorited BOOL`, `created_at TIMESTAMPTZ`                | —                                      |
| `hsr_party_members`               | `id UUID PK`, `party_id UUID FK`, `character_id TEXT`, `slot_index INT` (0–3)                                                         | UNIQUE(`party_id`, `slot_index`)       |

`light_cone_preferences` is the HSR twin of AE's `weapon_preferences`: an ordered array column (index 0 = first choice, no comparison operators) rather than a preference-rows child table, so the ranking saves atomically in one column update. `use_alt_portrait` is a cosmetic toggle for characters with an alternate portrait (the Trailblazer path forms). `hsr_relic_substats.relic_id` was the only FK child column without a supporting index; `idx_hsr_relic_substats_relic_id` backs both the roster load's `hsr_equipped_relics → hsr_relic_substats` embed and the substats RLS policies, which join back through `hsr_equipped_relics`.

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

`weapon_preferences` is stored as an ordered array column (not a child table) so the ranked list saves atomically in a single column update. It predates the `replace_preference_rows` RPC (see [Multi-Row Writes](#multi-row-writes-rpcs)) that made the HSR/N2E/P5X/ZZZ stat-chain preference tables atomic too; the array shape is kept because a pure ranking carries no per-entry operator and needs no child rows.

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

#### ZZZ Tables

| Table                  | Columns                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Constraints                                                                                                                                                                                                                                                              |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `zzz_tracked_agents`   | `id UUID PK`, `profile_id TEXT`, `agent_id TEXT`, `level INT NOT NULL DEFAULT 1`, `mindscape INT NOT NULL DEFAULT 0`, `core_skill INT NOT NULL DEFAULT 0`, `skill_progress SMALLINT NOT NULL DEFAULT 0`, `is_favorited BOOL`, `disc_suit_4_id TEXT`, `disc_suit_2_id TEXT`, `disc_comments TEXT`, `wengine_id TEXT`, `wengine_level INT NOT NULL DEFAULT 0`, `wengine_phase INT NOT NULL DEFAULT 1`, `wengine_preferences TEXT[] NOT NULL DEFAULT '{}'`, `created_at TIMESTAMPTZ` | UNIQUE(`profile_id`, `agent_id`), CHECK(`level BETWEEN 1 AND 60`), CHECK(`mindscape BETWEEN 0 AND 6`), CHECK(`core_skill BETWEEN 0 AND 6`), CHECK(`skill_progress BETWEEN 0 AND 2`), CHECK(`wengine_level BETWEEN 0 AND 60`), CHECK(`wengine_phase BETWEEN 1 AND 5`) |
| `zzz_equipped_discs`   | `id UUID PK`, `tracked_agent_id UUID FK`, `slot INT` (1–6), `suit_id TEXT`, `main_stat TEXT`                                                                                                                                                                                                                                                                                                                                                                                     | UNIQUE(`tracked_agent_id`, `slot`), CHECK(`slot BETWEEN 1 AND 6`)                                                                                                                                                                                                        |
| `zzz_disc_substats`    | `id UUID PK`, `disc_id UUID FK`, `stat_type TEXT`                                                                                                                                                                                                                                                                                                                                                                                                                                | Index on `disc_id`                                                                                                                                                                                                                                                       |
| `zzz_disc_preferences` | `id UUID PK`, `tracked_agent_id UUID FK`, `category TEXT`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                                                                                                                                                                                                                                                                                                                                                               | CHECK(`category IN ('slot4_main','slot5_main','slot6_main','sub_stats')`), CHECK(`operator_to_next IN ('>','>=','OR')`)                                                                                                                                                  |
| `zzz_parties`          | `id UUID PK`, `profile_id TEXT`, `name TEXT NOT NULL DEFAULT 'New Party'`, `notes TEXT`, `tier TEXT`, `is_favorited BOOL`, `bangboo_id TEXT`, `created_at TIMESTAMPTZ`                                                                                                                                                                                                                                                                                                           | —                                                                                                                                                                                                                                                                        |
| `zzz_party_members`    | `id UUID PK`, `party_id UUID FK`, `agent_id TEXT`, `slot_index INT` (0–2)                                                                                                                                                                                                                                                                                                                                                                                                        | UNIQUE(`party_id`, `slot_index`), CHECK(`slot_index BETWEEN 0 AND 2`)                                                                                                                                                                                                    |

Every `zzz_*` table has RLS enabled with the four user-scoped policies (`SELECT` / `INSERT` / `UPDATE` / `DELETE`): `zzz_tracked_agents` and `zzz_parties` compare `profile_id` to the caller's UID directly; `zzz_equipped_discs`, `zzz_disc_preferences`, and `zzz_party_members` reach ownership through an `EXISTS` join to their parent row, and `zzz_disc_substats` joins two levels up (`zzz_equipped_discs → zzz_tracked_agents`). All child FKs cascade on delete and are indexed (`profile_id` on the two parent tables, the FK column on each child).

- **Skill progress** — `skill_progress` is the single ordered aggregate described under the tracked-agent type (0 / 1 / 2 with `CHECK BETWEEN 0 AND 2`). It replaced an earlier set of five per-skill `skill_*_maxed` booleans: rows with all five flags set were backfilled to `2`, everything else restarted at `0`, and the boolean columns were dropped.
- **Drive Discs** — `zzz_equipped_discs` is one row per agent + slot (slots 1–3 fixed mains, 4–6 variable); `zzz_disc_substats` holds stat types only (no numeric values — HSR precedent). Suit picks and comments are single-select scalars on the parent row; the preference chains use the single-table category shape of `p5x_revelation_preferences`.
- **W-Engine** — the equipped engine lives as parent columns plus a ranked `wengine_preferences TEXT[]` (HSR Light Cone shape); level floor is 0 because ZZZ engines start at level 0.
- **Bangboo** — one companion pick per party, stored party-level as the nullable `bangboo_id` column referencing the static bangboo catalog (no FK by design: the catalog lives in the app bundle, not the DB).

#### CZN Tables

| Table                      | Columns                                                                                                                                                                                                                                                                                                                                                                                                  | Constraints                                                                                                                                                                                    |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `czn_tracked_combatants`   | `id UUID PK`, `profile_id TEXT`, `combatant_id TEXT`, `level INT NOT NULL DEFAULT 1`, `ego INT NOT NULL DEFAULT 0`, `potential_attained BOOL NOT NULL DEFAULT false`, `is_favorited BOOL`, `partner_id TEXT`, `partner_level SMALLINT NOT NULL DEFAULT 1`, `partner_ego SMALLINT NOT NULL DEFAULT 0`, `partner_preferences TEXT[] NOT NULL DEFAULT '{}'`, `fragment_comments TEXT`, `created_at TIMESTAMPTZ` | UNIQUE(`profile_id`, `combatant_id`), CHECK(`level BETWEEN 1 AND 62`), CHECK(`ego BETWEEN 0 AND 6`), CHECK(`partner_level BETWEEN 1 AND 60`), CHECK(`partner_ego BETWEEN 0 AND 4`)          |
| `czn_equipped_fragments`   | `id UUID PK`, `tracked_combatant_id UUID FK`, `slot SMALLINT` (1–6), `set_id TEXT`, `main_stat TEXT`                                                                                                                                                                                                                                                                                                     | UNIQUE(`tracked_combatant_id`, `slot`), CHECK(`slot BETWEEN 1 AND 6`)                                                                                                                          |
| `czn_fragment_substats`    | `id UUID PK`, `fragment_id UUID FK`, `stat_type TEXT`                                                                                                                                                                                                                                                                                                                                                    | Index on `fragment_id`                                                                                                                                                                         |
| `czn_fragment_preferences` | `id UUID PK`, `tracked_combatant_id UUID FK`, `category TEXT`, `stat TEXT`, `operator_to_next TEXT`, `order_index INT`                                                                                                                                                                                                                                                                                   | CHECK(`category IN ('slot4_main','slot5_main','slot6_main','sub_stats','target_set')`), CHECK(`operator_to_next IN ('>','>=','OR')`)                                                           |
| `czn_parties`              | `id UUID PK`, `profile_id TEXT`, `name TEXT NOT NULL DEFAULT 'New Party'`, `notes TEXT`, `tier TEXT`, `is_favorited BOOL`, `created_at TIMESTAMPTZ`                                                                                                                                                                                                                                                      | —                                                                                                                                                                                              |
| `czn_party_members`        | `id UUID PK`, `party_id UUID FK`, `combatant_id TEXT`, `slot_index INT` (0–2)                                                                                                                                                                                                                                                                                                                            | UNIQUE(`party_id`, `slot_index`), CHECK(`slot_index BETWEEN 0 AND 2`)                                                                                                                          |

Every `czn_*` table has RLS enabled with the four user-scoped policies in the ZZZ shape: `czn_tracked_combatants` and `czn_parties` compare `profile_id` to the caller's UID; `czn_equipped_fragments`, `czn_fragment_preferences`, and `czn_party_members` reach ownership through an `EXISTS` join to their parent row, and `czn_fragment_substats` joins two levels up. All child FKs cascade on delete and are indexed. The `assert_game_table` allowlist was widened to `czn_` in the same migration that created the tables.

- **Partner** — the equipped Partner lives as parent columns (`partner_id`, `partner_level`, `partner_ego`) plus a ranked `partner_preferences TEXT[]` (the AE weapon-preferences shape).
- **Memory Fragments** — the ZZZ Drive Disc tables renamed: `czn_equipped_fragments` is one row per combatant + slot (slots 1–3 fixed mains, 4–6 variable), `czn_fragment_substats` holds stat names only, and `czn_fragment_preferences` holds the single-table category chains. Comments stay a parent column.
- **Target-set composition** — the `target_set` category holds the composition (one row per targeted Set: `stat` = Set id, `operator_to_next` NULL, `order_index` = position). It replaced two parent columns, `fragment_set_4_id` / `fragment_set_2_id`, which could not express a 2+2+2 target: migration `20261113000000` widened the category CHECK, copied every existing pick into rows (4-piece first), and dropped both columns in one transaction.

#### DGM Tables

| Table                  | Columns                                                                                                                                                                                       | Constraints                                                                                                                                                                                                                                  |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dgm_tracked_products` | `id UUID PK`, `profile_id TEXT`, `product_id TEXT`, `is_favorited BOOL NOT NULL DEFAULT false`, `notes TEXT NOT NULL DEFAULT ''`, `progress TEXT[] NOT NULL DEFAULT '{}'`, `created_at TIMESTAMPTZ` | UNIQUE(`profile_id`, `product_id`)                                                                                                                                                                                                           |
| `dgm_tracked_variants` | `id UUID PK`, `tracked_product_id UUID FK`, `variant_id TEXT`, `wishlist BOOL NOT NULL DEFAULT false`, `sealed INT NOT NULL DEFAULT 0`, `boxed INT NOT NULL DEFAULT 0`, `loose INT NOT NULL DEFAULT 0`   | UNIQUE(`tracked_product_id`, `variant_id`), CHECK(`sealed >= 0`), CHECK(`boxed >= 0`), CHECK(`loose >= 0`), CHECK `dgm_tracked_variants_meaningful` (`wishlist OR sealed + boxed + loose > 0`)                                               |

The product row carries favorite, notes, and the game-progress item ids (`progress`, rewritten whole on every toggle through the debounced queue). A variant row exists only while it means something — wishlisted, or holding at least one copy — with one counter per condition (`sealed` / `boxed` / `loose`) and an independent `wishlist` flag; the client deletes the row instead of writing an empty one, and the `dgm_tracked_variants_meaningful` CHECK makes the database refuse an empty row too. Ownership is never stored: `owned` = any counter > 0. Variant writes are single-row upserts (resolved on `(tracked_product_id, variant_id)`) or deletes, and the variant rows are joined onto the product on load through the roster `extras` seam. There are no parties, equipment, or multi-row writes, so no RPC is involved. RLS: `dgm_tracked_products` compares `profile_id` to the caller's UID; `dgm_tracked_variants` is reached through its product's ownership (the HSR relic pattern). Both use the `(select auth.uid())` form from the start.

#### Multi-Row Writes (RPCs)

Every write that touches more than one row runs inside a **`SECURITY INVOKER` plpgsql function** so the steps commit or roll back as a unit, in one round trip, under the caller's own RLS policies. Table and column names arrive as data because the shapes are shared across games; each is validated by the `assert_game_table` allowlist (must match `^(hsr|r1999|n2e|ae|p5x|zzz|czn)_[a-z0-9_]+$` and resolve to an existing `public` table) and interpolated with `%I` quoting, so no untrusted SQL is ever assembled. `EXECUTE` is granted to `authenticated` only.

| Function                                                                                                             | Called by                                                    | What it does                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `replace_preference_rows(p_parent_id, p_delete_from, p_parent_update, p_inserts)`                                    | `savePreferenceRows` (HSR / N2E / P5X / ZZZ / CZN preference chains and the CZN target-set composition) | Deletes the child rows whose FK matches the parent id (one `{table, fk_column}` per child table), applies an optional column update to the parent row (raising if the row is not found), then inserts the new ordered rows per table — the former delete / update / reinsert call sequence as one statement. |
| `upsert_equipment_slot(p_table, p_row, p_conflict_columns, p_substat_table, p_substat_fk, p_substats)` → `uuid`      | `upsertEquipmentSlot` (`upsertRelic` for HSR, `upsertDisc` for ZZZ, `upsertFragment` for CZN) | Upserts the slot row on its unique key, deletes its old substat rows, inserts the new ones with the slot id filled in, and returns the slot row id.                                                                                                                       |
| `save_party(p_parties_table, p_members_table, p_profile_id, p_party_id, p_party_row, p_members)` → `uuid`            | `createPartyPersistence().saveParty` (every game with parties) | Inserts the party row (writing `profile_id`) or updates it by id (raising if no row matches — RLS makes a foreign party invisible), deletes its member rows on update, inserts the new member rows with `party_id` filled in, and returns the party id. `p_party_row` carries name/notes plus game extras (`tier`, `bangboo_id`, …). |

Both helpers share `insert_json_rows(p_table, p_rows)`, which inserts a JSONB array writing only the columns the rows carry so defaults (`id`, `created_at`) still apply. The mocked unit tests assert only the RPC payload shape; the functions' atomicity, RLS enforcement, and the allowlist are verified by applying the full migration history to a throwaway `postgres:16` container (see Known Limitations in `CLAUDE.md`).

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
| **Source**        | [Prydwen](https://www.prydwen.gg/persona-5x) — Gatsby page-data JSON endpoints (via the CloudFront origin): character list with codename, rarity, role, element; per-character detail pages for the Persona name and portrait image URLs. Thieves the origin lacks come from the hand-curated overlay seed `scripts/seeds/p5x-thieves.json` (full `P5xThief` shape + `imageSource` URL); upstream wins once the slug appears there.                                                                                                                          |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — thief portraits (256×256 webp) uploaded via ImageKit API. Supports `--reupload-all` and `--reupload-thieves` flags.                                                                                                                                                                                                             |
| **Process**       | 1. Fetch the character list page-data.<br>2. Fetch each character's detail page-data for the Persona name and hashed image URL; download/resize/upload portraits missing from ImageKit.<br>3. Regenerate `src/data/persona-5-phantom-x/thieves.ts`.<br>4. Create a PR if changes are detected.                                                                     |

#### ZZZ Data Update (`update-zzz-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Schedule**      | Weekly (Sunday 01:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Script**        | `scripts/update-zzz-data.mjs`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Sources**       | 1. [Enka.Network store](https://github.com/EnkaNetwork/API-docs/tree/master/store/zzz) (GitHub raw) — agents, Drive Disc suits, W-Engines; images from the Enka CDN.<br>2. [HoyoLab wiki API](https://wiki.hoyolab.com/) — Bangboo list and icons (the Enka store carries no bangboo file).<br>3. [ZZZ Fandom Wiki](https://zenless-zone-zero.fandom.com/) — reconciles the HoyoLab Bangboo list against its playable-Bangboo category; entries HoyoLab hides as stubs are supplemented with Fandom's rank and portrait. |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — agent portraits, disc suit icons, W-Engine icons, and Bangboo icons. Supports `--reupload-all`, `--reupload-agents`, `--reupload-discs`, `--reupload-wengines`, `--reupload-bangboos`.                                                                                                                                                                                                                                                                                             |
| **Process**       | 1. Fetch agents, disc suits, and W-Engines from the Enka store; fetch Bangboos from HoyoLab and reconcile with Fandom.<br>2. Download/upload the four asset classes missing from ImageKit.<br>3. Regenerate `src/data/zenless-zone-zero/agents.ts`, `disc_suits.ts`, `wengines.ts`, and `bangboos.ts`.<br>4. Create a PR if changes are detected.                                                                                                                                                                       |

#### CZN Data Update (`update-czn-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | Weekly (Sunday 02:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Script**        | `scripts/update-czn-data.mjs`, with the parsers in `scripts/lib/czn-partners.mjs`, `czn-fragments.mjs`, and the shared seed rules in `czn-seeds.mjs`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Sources**       | 1. [Game8](https://game8.co/games/Chaos-Zero-Nightmare/archives/558105) — the combatant list and taxonomy, from the character list's collection-browser JSON (`/api/tool_structural_mappings/<id>.json`, id read from the page every run); only `Released` items are emitted, ids are the kebab-case name slug, and Partners come from the Partner list (`archives/558133`) the same way. `scripts/seeds/czn-id-pins.json` pins a Game8 item id to its committed id where Game8 spells a name differently (`Lillian → lilian`), and a run that would drop a committed combatant, Partner, or set id aborts unless `--allow-removals`.<br>2. [Prydwen.gg](https://www.prydwen.gg/chaos-zero-nightmare/) via its CloudFront origin (the public host blocks generic fetchers; the origin stopped receiving builds in May 2026) — combatant card art from each joined slug's detail page-data and Partner icons from the Gatsby static query the partners page-data names (`/page-data/sq/d/<hash>.json`, hash read every run) — units Prydwen lacks use Game8's icon; Memory Fragment sets from the memory-fragments page's webpack component chunk, located each run through `webpack.stats.json` and parsed by regex — downloaded JavaScript is **never evaluated**.<br>3. Overlay seeds `scripts/seeds/czn-combatants.json`, `czn-partners.json`, `czn-fragment-sets.json` — hand-curated entries the upstream source lacks. Each carries the catalog shape plus `imageSource` and a `note`; an entry's `id` must be the kebab-case name slug the script would mint so tracked rows survive the hand-off, and the run warns once upstream covers it. Unreleased units are never seeded with guessed taxonomy. |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — combatant art under `chaos_zero_nightmare/combatants` (Prydwen's 262×358 `cardImage`, or Game8's 150–300 px icon for units Prydwen lacks, cropped by the app's default mugshot / avatar transforms), Partner icons under `chaos_zero_nightmare/partners`, set icons under `chaos_zero_nightmare/fragment-sets` (60², the largest Prydwen serves). Supports `--reupload-all`, `--reupload-combatants`, `--reupload-partners`, `--reupload-fragment-sets`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Process**       | 1. Fetch combatants, Partners, and sets; validate the three seeds and merge them after the fetched lists (upstream wins on an id collision).<br>2. Download/upload the three asset classes missing from ImageKit.<br>3. Regenerate `src/data/chaos-zero-nightmare/combatants.ts`, `partners.ts`, and `fragment_sets.ts` (the slot model in `fragments.ts` and the card short names in `fragment_set_short_names.ts` are hand-maintained and never generated).<br>4. Create a PR if changes are detected.                                                                                                                                                                                                                                                                                                                                                                                                       |

#### Digimon Data Update (`update-dgm-data.yml`)

The Digimon product catalog is **curated, not fetched** — external sources inform the seed but never overwrite it, so the workflow is manual-dispatch only (there is no upstream to poll).

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | `workflow_dispatch` only                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Script**        | `scripts/update-dgm-data.mjs`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Sources**       | 1. `scripts/seeds/dgm-products.json` — the hand-authored source of truth: products (one release each) with their variants (colourways / regional editions). Edited by hand in a normal PR; scope is the modern era (2010 onward).<br>2. `scripts/seeds/dgm-guides/<productId>.json` — one hand-written progress guide per product that has one (`overall` formula + tracks → groups → items with `hint` / `requires`), written once from the device and its manual; attached to the product by the script, which rejects a guide whose file name matches no product.<br>3. [Wikimon](https://wikimon.net/) (MediaWiki `api.php`, CC BY-SA 3.0) — the fact source for release dates, version lists, shell colourways, and product images. Each product names its Wikimon page; a variant's `imageSource` is `wikimon:<File name>`, resolved to a URL at run time. |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — variant images under `/digimon/devices/{variantId}.webp` (variant ids are the ImageKit asset names, never renamed). Supports `--reupload-all` and `--reupload-devices`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Process**       | 1. Validate the product seed (unique product/variant ids, required fields, region enum, 4-digit variant years, ≥1 variant per product) and each guide (acyclic `requires`, ids of the form `{trackId}:{slug}`).<br>2. Resolve `wikimon:` image sources via the Wikimon API; download/upload variant images missing from ImageKit.<br>3. Regenerate `src/data/digimon/products.ts` (`ALL_PRODUCTS` + `DGM_LINES`).<br>4. Create a PR if changes are detected.                                                                                                                                                                                                                                       |
| **Sync report**   | `node scripts/update-dgm-data.mjs --sync-wikimon` is a **report, never a write**: it fetches every referenced Wikimon page and prints, per product, colourways / versions with no variant, variant years the page does not list, gallery image candidates for unsourced variants, and pages in Wikimon's List of Virtual Pets that no product references. A human folds what matters into the seed by hand.                                                                                                                                                                                                                                                                                       |

Humulos / Digitama Hatchery is **not** a catalog source: its partner / friend / map guides may inform a hand-written progress guide as a cross-check, but no script ever fetches it. Fix products in the seed, then regenerate — never in `src/data/digimon/`.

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

- Users can **only access their own data** — all queries are filtered by `profile_id` matching the authenticated user's UID. Child tables (relics, substats, preference rows, party members, variants) reach ownership through an `EXISTS` join back to their owning row.
- RLS policies are defined on every table (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
- **`auth.uid()` is evaluated once per statement.** Every policy compares against `(select auth.uid())::text` rather than a bare `auth.uid()::text`: Postgres treats the bare call as volatile-per-row and re-runs it for each row a policy inspects (and, for the child-table `EXISTS` policies, per embedded row on every roster load), while the scalar-subquery form lets the planner hoist it into an InitPlan — the pattern Supabase's RLS performance guidance recommends. The rewrite was done generically over `pg_policies` in one migration: it reads back each policy's deparsed `USING` / `WITH CHECK` expression, replaces `auth.uid()` with `(SELECT auth.uid())`, and re-applies it with `ALTER POLICY` — policy names, commands, and roles untouched; policies already in the subquery form are skipped, so the migration is idempotent. Tables added since (`dgm_*`) are written in the subquery form from the start.
- **Multi-row writes keep RLS in force.** The `replace_preference_rows`, `upsert_equipment_slot`, and `save_party` functions are `SECURITY INVOKER` and run as the calling role, so every table access inside them goes through the caller's policies exactly as direct PostgREST calls would; an update to a row the caller does not own matches nothing and raises. The only `SECURITY DEFINER` function is `handle_new_user()`, which must write `user_profiles` during sign-up before the user has a session; its `search_path` is pinned to `public`.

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
| **Zenless Zone Zero**     | Agent portraits, Drive Disc suit icons, W-Engine icons, and Bangboo icons served via **ImageKit**. Sourced from the Enka.Network store / CDN and the HoyoLab wiki (Bangboos, reconciled with the ZZZ Fandom wiki) and uploaded by `scripts/update-zzz-data.mjs`. Falls back to local paths when ImageKit is not configured. |
| **Digimon Virtual Pets**  | Variant (device) images served via **ImageKit** under `/digimon/devices/{variantId}.webp`. Sourced from [Wikimon](https://wikimon.net/) file pages named in the curated seed and uploaded by `scripts/update-dgm-data.mjs`; variants with no sourced image fall back to their local path. |
