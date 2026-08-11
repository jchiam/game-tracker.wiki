# Game Trackers

This page details the features of each game tracker available in The JonZone Tracker.

---

## Honkai: Star Rail

**Route:** `/honkai-star-rail`

### Character Roster

- **80+ playable characters** from the game, including 5-star and 4-star rarities.
- Each character has **name**, **element** (Physical / Fire / Ice / Lightning / Wind / Quantum / Imaginary), and **Path** (Destruction / Hunt / Erudition / Harmony / Nihility / Preservation / Abundance / Remembrance / Elation).
- Characters and light cones are automatically synced from the [StarRailRes](https://github.com/Mar-7th/StarRailRes) community repository via a weekly GitHub Action.

### Tracking Features

#### Level & Traces

| Field               | Description                                                                |
| ------------------- | -------------------------------------------------------------------------- |
| **Level**           | Track character level (1–80).                                              |
| **Traces Attained** | Boolean flag indicating whether all traces (bonus abilities) are unlocked. |

#### Relic Management

Full relic equipment tracking across **6 slots**:

| Slot   | Description                                                           |
| ------ | --------------------------------------------------------------------- |
| Head   | Fixed main stat (HP).                                                 |
| Hands  | Fixed main stat (ATK).                                                |
| Body   | Variable main stat (CRIT Rate, CRIT DMG, HEAL %, Effect HIT %, etc.). |
| Feet   | Variable main stat (SPD %, ATK %, DEF %, etc.).                       |
| Sphere | Variable main stat (elemental DMG boost, physical DMG boost, etc.).   |
| Rope   | Variable main stat (Energy REG, Break Effect, ATK %, etc.).           |

Each relic records:

- **Relic set** it belongs to.
- **Main stat** type.
- Up to **4 sub-stats**, each with a stat type and value.

#### Light Cone (Equipment)

| Field                | Description                                                                              |
| -------------------- | ---------------------------------------------------------------------------------------- |
| **Light Cone**       | Select equipped light cone from ~165 available options, filtered to the character's Path (equipping is path-locked in game). |
| **Light Cone Level** | Light cone level (1–80).                                                                 |
| **Superimposition**  | Superimposition rank (S1–S5).                                                            |

#### Build Preferences

Define your ideal build for each character:

- **Preferred main stats** per slot (Body / Feet / Sphere / Rope), with ordered priority.
- **Preferred sub-stats** with ordered priority list.
- **Operators** between preferences: `>` (strictly greater priority), `>=` (equal or next), `OR` (equally preferred).
- **Comments** — free-text notes per character.

#### Relic Scoring

The tracker automatically scores each character's equipped relics **0–100%** based on how well they match your build preferences:

- **Main stat contribution:** 40% of total score.
- **Sub-stat contribution:** 60% of total score.
- Scores are weighted by the priority order and operators defined in build preferences.
- Characters can be **sorted by relic score** to quickly identify who needs improvement.

#### Favorites

- Pin characters as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by character name, element, or path using [Fuse.js](https://fusejs.io/).
- **Sort** roster alphabetically or by relic score.

#### Party Management

- **Create, edit, and delete** named parties.
- Each party holds up to **4 characters** with assigned slot positions.
- Parties support custom **names** and **notes**.
- Parties are stored per user profile in the database.

---

## Reverse: 1999

**Route:** `/reverse-1999`

### Arcanist Roster

- **80+ arcanists** from the game, including 6-star and 5-star rarities.
- Each arcanist has **name**, **Afflatus** (Star / Intellect / Spirit / Plant / Beast / Mineral), and **damage type** (Mental / Real).
- Arcanist and psychube data is synced weekly from multiple community sources via a GitHub Action:
  - [kornblume](https://github.com/windbow27/kornblume) — arcanist list, rarity, afflatus, image IDs.
  - [Reverse: 1999 Fandom Wiki](https://reverse-1999.fandom.com/) — arcanist damage types, and full psychube catalogue (list, rarities, images) via MediaWiki batch API.
  - [CN ArcanistMap](https://github.com/myssal/Reverse-1999-CN-Asset) — headicon IDs for arcanist mugshots.

### Tracking Features

#### Level

| Field     | Description                  |
| --------- | ---------------------------- |
| **Level** | Track arcanist level (1–60). |

#### Progression

| Field               | Description                                             |
| ------------------- | ------------------------------------------------------- |
| **Portrait Level**  | Portrait upgrade stage (0–5; maximum varies by rarity). |
| **Resonance Level** | Resonance grid progress (0–15).                         |
| **Euphoria Stage**  | Post-v2.0 enhancement stage (E0–E4).                    |

#### Psychube (Equipment)

| Field              | Description                                           |
| ------------------ | ----------------------------------------------------- |
| **Psychube**       | Select equipped psychube from ~150 available options. |
| **Psychube Level** | Psychube enhancement level (1–60).                    |
| **Amplification**  | Amplification tier (A1–A5).                           |

#### Favorites

- Pin arcanists as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by arcanist name, afflatus, or damage type.
- **Sort** roster alphabetically or by level.

---

## Neverness to Everness

**Route:** `/neverness-to-everness`

### Esper Roster

- **17 playable espers** (including both Zero variants merged), across S-Rank and A-Rank rarities.
- Each esper has **name**, **Esper Type** (Cosmos / Incantation / Anima / Psyche / Lakshana / Chaos), **Arc Type** (Solid / Liquid / Gas / Plasma / Synthesis), and **combat roles** (Damage, Main DPS, Burst DPS, DoT, Survival, Shield, Healing, Buff, Control, DMG Boost, etc.).
- Esper data is synced weekly from the [everness.info GraphQL API](https://everness.info/api/graphql) via a GitHub Action. Character avatar images come from the [NTE_Assets](https://github.com/Waifus-Grace/NTE_Assets) GitHub repository.

### Tracking Features

#### Level

| Field     | Description               |
| --------- | ------------------------- |
| **Level** | Track esper level (1–90). |

#### Progression

| Field         | Description                                     |
| ------------- | ----------------------------------------------- |
| **Awakening** | 6 individual toggle slots (A1–A6), each on/off. |

#### Arc (Weapon)

| Field         | Description                                    |
| ------------- | ---------------------------------------------- |
| **Arc**       | Select equipped arc from 44 available options. |
| **Arc Level** | Arc enhancement level (1–80).                  |
| **Arc Tier**  | Tier upgrade stage (T1–T5).                    |

#### Console

The **Console** is the esper's equipment housing — it holds the cartridge and modules. On the card, the cartridge, modules, and target-build sections are grouped under a labeled **Console** section after the Arc.

##### Modules

| Field       | Description                                                          |
| ----------- | -------------------------------------------------------------------- |
| **Modules** | Done/not-done flag — modules configured for this esper (✓/✗ chip). |

##### Cartridge

| Field            | Description                                                   |
| ---------------- | ------------------------------------------------------------- |
| **Cartridge ID** | Named cartridge identity (e.g. `Cosmos_orange`).              |
| **Rarity**       | B (Blue), A (Pink), or S (Orange).                            |
| **Main Stat**    | 1 main stat from 15 possible types.                           |
| **Sub Stats**    | Up to 4 sub stats from 11 possible types.                     |
| **Level**        | Enhancement level (0–20); sub stats unlock at +5/+10/+15/+20. |

> **Main/sub independence:** N2E cartridge main and sub stats roll independently — the same stat may appear as both the main stat and a sub stat on one cartridge (e.g. `Cycle Intensity` main + `Cycle Intensity` sub). This differs from HSR relics and P5X revelations, where a piece's main stat is excluded from its own sub-stat pool. The cartridge scorer therefore keeps the main stat in the achievable sub pool. Sub-stat rows still cannot repeat each other.

Cartridge editing uses a modal dialog with two tabs (matching the HSR relic editor pattern):

- **Equip Cartridge** — set rarity, main stat, sub stats, level.
- **Build Preferences** — define preferred main/sub stat priority chains with operators.

#### Cartridge Scoring

The tracker scores each esper's equipped cartridge **0–100%** based on build preferences:

- **Main stat contribution:** 40% of total score.
- **Sub-stat contribution:** 60% of total score.
- Grade badges: S (90+), A (70–89), B (50–69), C (30–49), D (<30).

#### Favorites

- Pin espers as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by esper name, esper type, arc type, or combat roles.
- **Sort** roster alphabetically or by level.

#### Party Management

- **Create, edit, and delete** named parties.
- Each party holds up to **4 espers** with assigned slot positions.
- Parties support custom **names**, **notes**, and **tier** ratings.

---

## Arknights: Endfield

**Route:** `/arknights-endfield`

### Operator Roster

- Playable operators across 4-star, 5-star, and 6-star rarities.
- Each operator has **name**, **Class** (Vanguard / Guard / Defender / Striker / Caster / Supporter), **Element** (Nature / Heat / Physical / Cryo / Electric), and **Weapon** type (Sword / Greatsword / Polearm / Handcannon / Arts Unit).
- Operator portrait images are seeded from [Prydwen.gg](https://www.prydwen.gg/) and uploaded to ImageKit.

### Tracking Features

#### Investment

| Field        | Description                                   |
| ------------ | --------------------------------------------- |
| **Level**    | Track operator level (1–90).                  |
| **Phase**    | Ascension phase (P0–P5).                      |
| **Skills**   | All-or-nothing flag — all skills maxed (y/n). |

Each field renders a compact stat chip on the card, colored along a shared rust → teal investment gradient.

#### Weapon

| Field            | Description                                                            |
| ---------------- | --------------------------------------------------------------------- |
| **Weapon**       | Select an equipped weapon from those matching the operator's class.   |
| **Weapon Level** | Weapon enhancement level (1–90).                                      |

The weapon picker lists options sorted by **rarity (highest first), then name (A–Z)**.

#### Preferred Weapons

Define an ordered ranking of ideal weapons for each operator:

- **Ranked list** of preferred weapons (first choice = highest priority), reorderable with up/down controls and removable per item.
- Weapons are referenced by **id**; the picker shows the same name + rarity label as the equip selector.
- A **match badge** on the card shows where the equipped weapon ranks in the preference list (`#1`, `#2`, … or `Off-build`), colored by rank — first choice reads full teal, lower ranks step toward rust.

#### Favorites

- Pin operators as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by operator name, class, element, or weapon type.
- **Sort** roster alphabetically or by level.

#### Party Management

- **Create, edit, and delete** named parties (squads).
- Each party holds up to **4 operators** with assigned slot positions.
- Parties support custom **names** and **notes**.
- Parties are stored per user profile in the database.

---

## Persona 5: The Phantom X

**Route:** `/persona-5-phantom-x`

### Thief Roster

- Playable Phantom Thieves across 4-star and 5-star rarities.
- Each Thief has **name**, **codename** (e.g. Panther), **Persona name** (e.g. Carmen), **role** (Prydwen's job taxonomy, e.g. Single-target / Navigator / Virtuoso), and **element** (e.g. Fire / Psychokinesis / Gun).
- The catalog and Thief portraits are automatically synced from [Prydwen.gg](https://www.prydwen.gg/) via a weekly GitHub Action.

### Tracking Features

#### Investment

| Field         | Description                                 |
| ------------- | ------------------------------------------- |
| **Level**     | Track Thief level (1–80).                   |
| **Awareness** | Duplicate rank (A0–A6), segmented buttons.  |

Each field renders a compact stat chip on the card, colored along the shared investment gradient.

#### Skill Progress

| Field              | Description                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| **Skill Progress** | Ordered progression 0–2: `0` not started, `1` all skills at the Lv8 incense cap, `2` Rose Lv10 max. |

Edited via a two-option segmented row (**Lv8** / **Rose Lv10**). Stage 2 gates behind stage 1 by construction — the ordered value makes invalid combinations unrepresentable (previously two coupled booleans). Stage 1 is the **rose-gated** state, shown as a 🌹 badge on the card; stage 2 shows "Skills ✓". A dedicated **🌹 Gated** filter chip in the roster toolbar narrows the view to only rose-gated Thieves.

#### Mindscape

| Field         | Description                                                                                                    |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| **Mindscape** | Ordered progression 0–2: `0` not started, `1` Outer half maxed, `2` Inner maxed (= whole tree; Inner gates behind Outer). |

Edited via a two-option segmented row (**Outer** / **Inner**), identical in shape to Skill Progress.

#### Weapon

| Field            | Description                                                 |
| ---------------- | ----------------------------------------------------------- |
| **Weapon Rarity**| Required (2★–5★); defaults to 2★ (every Thief has a 2★ weapon for free). |
| **Weapon Level** | Enhancement level (1–80).                                   |
| **Weapon Forge** | Forge upgrade tier (F0–F6, dupe-based).                     |

Summary chip: `⚔ 5★ F4` colored by forge investment gradient.

#### Revelation Cards

Full per-slot gear tracking across **5 slots** (analogous to HSR relics):

| Slot  | Main Stat                                                    |
| ----- | ------------------------------------------------------------ |
| Sun   | Fixed (Flat HP).                                             |
| Moon  | Variable (ATK%, DEF%, HP%, HP Recovery%, DMG Multiplier%).   |
| Star  | Variable (ATK%, DEF%, HP%, Crit Rate%, Crit Multiplier%, Ailment Accuracy%). |
| Sky   | Variable (ATK%, DEF%, HP%, Speed, SP Recovery%).             |
| Space | Fixed (Flat ATK & Flat DEF).                                 |

Each card records:

- **Heavens set** (Sun/Moon/Star/Sky) or **Space set** it belongs to.
- **Main stat** type (fixed for Sun and Space, variable for Moon/Star/Sky).
- Up to **4 sub-stats**, each with a stat type and numeric value (stored as JSONB).

Summary chip shows dominant Heavens set with piece count (e.g. "Strife 4pc + Meditation").

#### Build Preferences (Revelations)

Define your ideal revelation build for each Thief via a modal dialog:

- **Preferred Heavens set** and **preferred Space set** dropdowns.
- **Main stat preferences** per variable slot (Moon/Star/Sky), with ordered priority chains.
- **Substat preferences** with ordered priority list from 13 available substats.
- **Operators** between preferences: `>` (strictly greater), `>=` (equal or next), `OR` (equally preferred).

The Revelation Editor Modal follows the canonical build-preference layout (matching HSR relics and N2E cartridges): two tabs — **Equip Cards** and **Build Preferences**.

#### Revelation Scoring

The tracker scores each Thief's equipped revelation cards **0–100%** based on build preferences:

- **Set contribution:** 35% — graded Heavens-set match (up to 4 pieces) + gated Space-set match.
- **Main stat contribution:** 30% — per-slot main match averaged over all five slots (Sun/Space fixed mains always match; an empty preference chain is treated as don't-care).
- **Sub-stat contribution:** 35% — per-slot sub match normalized against the **best legal card** (the achievable substat pool, excluding the slot's occupied main stat, top 4 distinct).
- Grade badges: S / A / B / C / D via the shared score badge.
- Thieves can be **sorted by revelation score** to surface who needs improvement.

#### Favorites

- Pin Thieves as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by Thief name, codename, Persona name, role, or element.
- **Sort** roster alphabetically or by level.
- A **weak-weapon filter chip** in the roster toolbar narrows the view to Thieves whose equipped weapon rarity is below 5★.

#### Persona Catalog

- ~149 equippable Personas from the game's roster (auto-synced from Prydwen).
- Each Persona has **name**, **rarity**, **role**, **element**, and portrait.
- Personas are Wonder's equipment — assigned to party slots, not individually tracked.

#### Party Management

- **Create, edit, and delete** named parties.
- Each party uses an **8-slot model** with two grouped panels:
  - **Wonder's Team** (4 slots): Wonder (fixed, always present) + 3 Persona equipment slots.
  - **Phantom Thieves** (4 slots): 3 active Phantom Thieves + 1 **Navigator** (an off-field support Thief, `role = 'Navigator'`, restricted to its own slot). Both draw from the user's tracked roster.
- The party editor renders slot groups as labeled panels with distinct accent colors.
- Parties support custom **names**, **notes**, **tier** ratings, and a **favorite** toggle.
- Parties are stored per user profile in the database.

---

## Shared Features

### Authentication Gate

- Unauthenticated users see a **selection page** with game cards.
- Clicking a game card without being logged in triggers **Google Sign-In** with a redirect back to the selected game tracker.
- A **"Requires Login"** badge is shown on game cards for unauthenticated users.

### Game Switcher

- A dropdown menu in the navbar allows **quick switching** between game trackers.
- Includes a **"Back to Selection"** link to return to the game selection page.
- The switcher is **only visible** on tracker pages (hidden on the selection page).

### Debounced Saves

- All changes are **batched and debounced** (1-second window) before being written to the database.
- A **"Saving..." toast** indicator is shown while saves are in flight.
- A **`beforeunload` guard** warns users if they attempt to leave the page with pending saves.

### Responsive Design

- The UI uses a **dark theme** with custom CSS.
- Layout adapts for different screen sizes using CSS Grid and Flexbox.
