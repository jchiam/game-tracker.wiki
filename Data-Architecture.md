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
  level: number; // 1–100; live cap 80/90/100 derived from Mindscape Core (p5xLevelCap), never clamped to it
  awareness: number; // 0–6 (A0–A6 duplicate ranks)
  skillProgress: number; // 0 not started, 1 skills at the Lv8 incense cap, 2 rose-maxed past the gate to Lv10
  mindscapeProgress: number; // 0 not started, 1 Outer half maxed, 2 Venus-gated (Inner waiting on the Venus Gem), 3 whole tree maxed
  mindscapeCoreProgress: number; // 0 none, 1 Activated, 2 Advancement 1, 3 Advancement 2, 4 Amplification 1, 5 Amplification 2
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

The catalog's `hasMindscapeCore` flag marks Thieves eligible for Mindscape Core. The level cap is derived, never stored: 80, then 90 at Advancement 1 and 100 at Advancement 2, for eligible Thieves only. DB columns: `mindscape_core_progress SMALLINT CHECK 0..5`, `mindscape_progress` `CHECK 0..3` (widened from 0..2 by jonzone-supabase migration `20261211000000`, which remapped the old `2` to `3`), and `level` is bounded 1..100.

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

#### Silver Palace

**Tracked Character** — extends the static `SpCharacter` definition:

```typescript
interface SpTrackedCharacter extends SpCharacter {
  dbId?: string;
  isFavorited: boolean;
  level: number; // 1–80
  psyche: number; // 0–6 duplicate rank, shown as P0–P6
  avatarVariant: string | null; // id of the chosen portrait (SpCharacter.variants); null or a stale id resolves to the first variant
  motiveId: string | null; // catalog id of the equipped Motive (from motives.ts), a hand-assigned kebab slug
  motiveLevel: number; // 1–80
  motiveRank: number; // 1–5 refinement rank, shown as R1–R5
  motivePreferences: string[]; // ordered ALL_SP_MOTIVES ids, highest priority first, no duplicates
  implementHead: string | null; // equipped Implement set per slot: ALL_SP_IMPLEMENT_SETS id, or null when empty
  implementNeck: string | null;
  implementSecondary: string | null;
  implementAccessory: string | null;
  implementSetPreferences: string[]; // ordered ALL_SP_IMPLEMENT_SETS ids, highest priority first, no duplicates
  implementComments: string;
}
```

The **Motive** is the weapon analog and the twin of the CZN Partner: columns on the character row plus an atomic `TEXT[]` ranking. A Motive's passive is active only while its Identity equals the character's, so the picker and the preference options offer same-Identity Motives only (an equipped off-Identity Motive stays listed). The ranges live in `src/hooks/silver-palace/characterLimits.ts` and are mirrored by CHECK constraints on `sp_tracked_characters`.

**Implements** are the gear: four slots, each storing only a set id, because a piece's stats are fixed by its set and slot. They live on the character row too (`implement_head`, `implement_neck`, `implement_secondary`, `implement_accessory`, `implement_set_preferences`, `implement_comments`). The slot model (order, labels, glyphs) is hand-maintained in `src/data/silver-palace/implements.ts`; the set catalog in `implementSets.ts` is generated. A set id the catalog no longer lists is kept and counted, never dropped.

**Avatar variants.** A catalog character may carry `variants` (id, label, image); the Detective has `male` and `female`. The tracked row stores only the chosen id, and `resolveCharacterImage` (`src/pages/silver-palace/components/characterImage.ts`) turns it into the portrait for the card and the party views.

**Catalog ids are frozen.** Character and Motive ids are hand-assigned in the seeds, never derived from a name by code, and tracked rows key on them. A rename in the game changes `name`, never `id`.

**Party:** Uses the shared `Party` / `PartyMember` interfaces with the default 4-character party (`slotIndex` 0–3). Parties carry `tier` and `isFavorited`; there is no companion slot.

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

The schema (tables, constraints, RLS policies, RPCs) is owned by the separate [`jonzone-supabase`](https://github.com/jchiam/jonzone-supabase) repo, which manages the Supabase project shared with tcg-tracker and toy-tracker. game-tracker's tables live in the `public` schema. The table, column, and RPC reference is [`docs/game-tracker.md`](https://github.com/jchiam/jonzone-supabase/blob/main/docs/game-tracker.md); the shared pieces (`user_profiles`, its sign-up trigger, RLS conventions) are in [`docs/shared.md`](https://github.com/jchiam/jonzone-supabase/blob/main/docs/shared.md). This repo holds no migrations.

App-side contracts that depend on it:

- **Profiles are provisioned server-side.** The `user_profiles` row every tracked-entity FK points at is created by the `on_auth_user_created` trigger at sign-up, never by the client, so a roster add is a single insert.
- **Multi-row writes are RPCs.** Preference chains, equipped slots, and party saves go through `savePreferenceRows`, `upsertEquipmentSlot`, and `createPartyPersistence().saveParty`, which call the `replace_preference_rows`, `upsert_equipment_slot`, and `save_party` functions in one atomic round trip. Never reintroduce a client-side call sequence for these.
- **Column names are service-private.** Hooks emit typed camelCase patches; the service layer maps them to snake_case columns (see [Data Flow Pattern](#data-flow-pattern)).


---

## Data Population

### Static Data

Character/arcanist rosters, relic sets, and reference data are stored as **static TypeScript arrays** in `src/data/<game>/`. These are bundled into the application at build time and serve as the "available" rosters that users can track.

### Automated Data Updates

Weekly GitHub Actions pull updated character data from community sources and regenerate the static data files. Two catalogs are curated instead and have no upstream to poll: Digimon (manual-dispatch workflow) and Silver Palace (no workflow).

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
| **Source**        | [Prydwen](https://www.prydwen.gg/persona-5x) — Gatsby page-data JSON endpoints (via the CloudFront origin): character list with codename, rarity, role, element; per-character detail pages for the Persona name and portrait image URLs. Thieves the origin lacks come from the hand-curated overlay seed `scripts/seeds/p5x-thieves.json` (full `P5xThief` shape + `imageSource` URL); upstream wins once the slug appears there.<br>[Lufelnet](https://lufel.net) — `hasMindscapeCore` from the global character table (`data/character_info_glb.js`, `has_innate: true`), scanned as text and **never evaluated**. Korean entry keys join to thief ids only through `scripts/seeds/p5x-lufel-pins.json`; an unpinned flag or a pin outside the catalog fails the run, and flags are add-only (`--allow-removals` to clear one). The KR table (`data/character_info.js`) is read as a report only: Thieves flagged in KR but not yet on global are printed so their pins can be written early.                                                                                                                          |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — thief portraits (256×256 webp) uploaded via ImageKit API, plus the Everlasting Incense and Venus Gem gate item icons (from Lufelnet's material calculator) under `persona_5_phantom_x/items`. Supports `--reupload-all`, `--reupload-thieves`, and `--reupload-items` flags; a failed item icon upload only warns.                                                                                                                                                                                                             |
| **Process**       | 1. Fetch the character list page-data.<br>2. Fetch each character's detail page-data for the Persona name and hashed image URL; download/resize/upload portraits missing from ImageKit.<br>3. Resolve Mindscape Core flags from Lufelnet (before any upload or codegen) and print the KR heads-up.<br>4. Upload gate item icons missing from ImageKit (shared step in `scripts/lib/item-icons.mjs`).<br>5. Regenerate `src/data/persona-5-phantom-x/thieves.ts`.<br>6. Create a PR if changes are detected; its body lists each Thief newly flagged with Mindscape Core.                                                                     |

#### ZZZ Data Update (`update-zzz-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Schedule**      | Weekly (Sunday 01:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Script**        | `scripts/update-zzz-data.mjs`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Sources**       | 1. [Enka.Network store](https://github.com/EnkaNetwork/API-docs/tree/master/store/zzz) (GitHub raw) — agents, Drive Disc suits, W-Engines; images from the Enka CDN.<br>2. [HoyoLab wiki API](https://wiki.hoyolab.com/) — Bangboo list and icons (the Enka store carries no bangboo file).<br>3. [ZZZ Fandom Wiki](https://zenless-zone-zero.fandom.com/) — reconciles the HoyoLab Bangboo list against its playable-Bangboo category; entries HoyoLab hides as stubs are supplemented with Fandom's rank and portrait. |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — agent portraits, disc suit icons, W-Engine icons, and Bangboo icons, plus the Hamster Cage Pass gate item icon (HoYoWiki) under `zenless_zone_zero/items`. Supports `--reupload-all`, `--reupload-agents`, `--reupload-discs`, `--reupload-wengines`, `--reupload-bangboos`, `--reupload-items` (a failed item icon upload only warns).                                                                                                                                                                                                                                                                                             |
| **Process**       | 1. Fetch agents, disc suits, and W-Engines from the Enka store; fetch Bangboos from HoyoLab and reconcile with Fandom.<br>2. Download/upload the four asset classes missing from ImageKit.<br>3. Regenerate `src/data/zenless-zone-zero/agents.ts`, `disc_suits.ts`, `wengines.ts`, and `bangboos.ts`.<br>4. Upload the gate item icon last.<br>5. Create a PR if changes are detected.                                                                                                                                                                       |

#### CZN Data Update (`update-czn-data.yml`)

| Aspect            | Detail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schedule**      | Weekly (Sunday 02:00 UTC), also manually triggerable via `workflow_dispatch`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Script**        | `scripts/update-czn-data.mjs`, with the list and taxonomy mapping in `scripts/lib/czn-metadecks.mjs`, the set parser in `czn-fragments.mjs`, the face crops in `czn-face-crop.mjs`, the reupload modes and face-crop upload loop in `czn-art.mjs`, and the shared seed rules (id pins, Partner holds, art overrides) in `czn-seeds.mjs` |
| **Sources**       | 1. [CZN Meta Decks](https://cznmetadecks.com/characters) — the combatant and Partner lists, taxonomy, and art. The game's own unit catalogs (`catalog/v2/en/combatants.<hash>.json`, `partners.<hash>.json` on `cdn.czndecksmeta.com`, keyed by the game's character id) are located through the characters page every run. Combatants are emitted when the catalog marks them `released`; the Partner catalog has no such flag, so `scripts/seeds/czn-partner-holds.json` withholds unreleased Partners by `charId` and the auto-PR lists every added unit for review. Internal names map to display spelling (`knight` → Vanguard, `EGO_NARCISSISM` → Justice, `iron_rain` → Ironrain). Ids are the kebab-case name slug; `scripts/seeds/czn-id-pins.json` pins a `charId` to its committed id where the game spells a name differently (`Lillian → lilian`), and a run that would drop a committed combatant, Partner, or set id aborts unless `--allow-removals`. The catalog lists no combatant faction, so committed factions carry forward. Each unit's 804×924 transparent portrait and 124² face icon are keyed by the same id; `scripts/seeds/czn-art-overrides.json` sets a combatant's face box by hand.<br>2. [Prydwen.gg](https://www.prydwen.gg/chaos-zero-nightmare/) via its CloudFront origin (the public host blocks generic fetchers; the origin stopped receiving builds in May 2026) — Memory Fragment sets only, from the memory-fragments page's webpack component chunk, located each run through `webpack.stats.json` and parsed by regex — downloaded JavaScript is **never evaluated**.<br>3. Overlay seeds `scripts/seeds/czn-combatants.json`, `czn-partners.json`, `czn-fragment-sets.json` — hand-curated entries the upstream source lacks. Each carries the catalog shape plus `imageSource` and a `note`; an entry's `id` must be the kebab-case name slug the script would mint so tracked rows survive the hand-off, and the run warns once upstream covers it. Unreleased units are never seeded with guessed taxonomy.<br>Game8 is not a source: its AWS WAF bot challenge blocks GitHub-hosted runners, so the weekly workflow could not run while it supplied the lists (until December 2026). |
| **Image Hosting** | [ImageKit](https://imagekit.io/) — combatant portraits under `chaos_zero_nightmare/combatants` (the Meta Decks portrait with its transparent margin trimmed, so the app's default mugshot transform frames it) and square face crops under `chaos_zero_nightmare/combatant_faces` (≤256 px, cut from the portrait where the game's face icon matches it, shown in party slots through `getCznCombatantFaceUrl`), Partner icons under `chaos_zero_nightmare/partners` (the same face crop of the Partner's portrait; icons uploaded before December 2026 are Prydwen's and are kept), set icons under `chaos_zero_nightmare/fragment_sets` (60², the largest Prydwen serves). Supports `--reupload-all`, `--reupload-combatants` (portraits and faces), `--reupload-combatant-faces`, `--reupload-partners`, `--reupload-fragment-sets`. A reupload keeps the same path, so purge the ImageKit cache for the affected URLs afterwards. |
| **Process**       | 1. Fetch combatants, Partners, and sets; validate the three seeds and merge them after the fetched lists (upstream wins on an id collision).<br>2. Download/upload the three asset classes missing from ImageKit.<br>3. Regenerate `src/data/chaos-zero-nightmare/combatants.ts`, `partners.ts`, and `fragment_sets.ts` (the slot model in `fragments.ts` and the card short names in `fragment_set_short_names.ts` are hand-maintained and never generated).<br>4. Create a PR if changes are detected.                                                                                                                                                                                                                                                                                                                                                                                                       |

#### Silver Palace Data Update (no workflow)

The Silver Palace catalogs are **curated, not fetched**, like the Digimon catalog, and there is no workflow at all: the script is run by hand after a seed edit.

| Aspect            | Detail |
| ----------------- | ------ |
| **Schedule**      | None. Run `node scripts/update-sp-data.mjs` locally after editing a seed. |
| **Script**        | `scripts/update-sp-data.mjs`, with the seed validators and the removal guard in `scripts/lib/sp-seeds.mjs`, the catalog codegen and read-back in `scripts/lib/sp-codegen.mjs`, and the crop and webp step in `scripts/lib/sp-art.mjs` |
| **Sources**       | 1. `scripts/seeds/sp-characters.json`, `scripts/seeds/sp-motives.json` and `scripts/seeds/sp-implement-sets.json`, the hand-authored source of truth (20 characters, 71 Motives, 17 Implement sets). Each entry carries its frozen `id`, its taxonomy, an `imageSource` URL, and for a character a crop box and optional `variants`.<br>2. Launch data was read by a person from [Prydwen.gg](https://www.prydwen.gg/silver-palace/) and cross-checked against the Silver Palace Fandom wiki and silverpalacegame.wiki. **No script fetches Prydwen**: it answers scripts with a bot challenge.<br>3. [silverpalacegame.wiki](https://silverpalacegame.wiki/), the one image host the seeds name; the script downloads only each entry's `imageSource`. |
| **Image Hosting** | [ImageKit](https://imagekit.io/): character portraits and variants under `silver_palace/characters` (`{id}.webp`, `{id}--{variantId}.webp`; cropped to the seed's box so the head sits at the top) Motive art under `silver_palace/motives`, and Implement set icons (each set's Head piece art) under `silver_palace/implement_sets`. Supports `--reupload-all`, `--reupload-characters`, `--reupload-motives`, `--reupload-implement-sets`. |
| **Process**       | 1. Validate the three seeds (unique kebab-case ids, required fields, rarity ranges, https image sources, crop boxes, avatar variants).<br>2. Compare the seed ids with the committed catalogs and abort if one is missing, unless `--allow-removals` is passed. A committed catalog the script cannot fully read back also aborts the run. An image whose upload fails is reported as failed and listed as missing.<br>3. Regenerate `src/data/silver-palace/characters.ts` and `motives.ts` (rarity descending, then name).<br>4. Crop, convert to webp, and upload the images missing from ImageKit (skipped without ImageKit keys). |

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
- Policy patterns (the `(select auth.uid())` form, `EXISTS` joins for child tables) are documented in [`jonzone-supabase/docs/shared.md`](https://github.com/jchiam/jonzone-supabase/blob/main/docs/shared.md#row-level-security-conventions); how the `SECURITY INVOKER` RPCs keep RLS in force is in [`docs/game-tracker.md`](https://github.com/jchiam/jonzone-supabase/blob/main/docs/game-tracker.md#rls-inside-rpcs).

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
| **Persona 5: The Phantom X** | Thief portraits and gate item icons (Everlasting Incense, Venus Gem) served via **ImageKit**. Sourced from [Prydwen.gg](https://www.prydwen.gg/) and uploaded by the data update workflow (`scripts/update-p5x-data.mjs`). Falls back to local paths when ImageKit is not configured. |
| **Zenless Zone Zero**     | Agent portraits, Drive Disc suit icons, W-Engine icons, Bangboo icons, and the Hamster Cage Pass gate item icon served via **ImageKit**. Sourced from the Enka.Network store / CDN and the HoyoLab wiki (Bangboos, reconciled with the ZZZ Fandom wiki) and uploaded by `scripts/update-zzz-data.mjs`. Falls back to local paths when ImageKit is not configured. |
| **Silver Palace**         | Character portraits (with the Detective's two variants) Motive art and Implement set icons served via **ImageKit** under `silver_palace/characters`, `silver_palace/motives` and `silver_palace/implement_sets`. Sourced from [silverpalacegame.wiki](https://silverpalacegame.wiki/) URLs named in the curated seeds, cropped and converted to webp by `scripts/update-sp-data.mjs`. Small avatars use a fixed top-square crop (`getSpCharacterAvatarUrl`) because face detection often misses the painted portraits. Falls back to local paths when ImageKit is not configured. |
| **Digimon Virtual Pets**  | Variant (device) images served via **ImageKit** under `/digimon/devices/{variantId}.webp`. Sourced from [Wikimon](https://wikimon.net/) file pages named in the curated seed and uploaded by `scripts/update-dgm-data.mjs`; variants with no sourced image fall back to their local path. |
