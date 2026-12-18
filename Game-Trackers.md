# Game Trackers

This page details the features of each tracker available in The JonZone Tracker: the eight live-service rosters — **Honkai: Star Rail**, **Zenless Zone Zero**, **Reverse: 1999**, **Persona 5: The Phantom X**, **Arknights: Endfield**, **Neverness to Everness**, **Chaos Zero Nightmare**, and **Silver Palace** — and the **Digimon Virtual Pets** collection tracker.

---

## Honkai: Star Rail

**Route:** `/honkai-star-rail`

### Character Roster

- **80+ playable characters** from the game, including 5-star and 4-star rarities.
- Each character has **name**, **element** (Physical / Fire / Ice / Lightning / Wind / Quantum / Imaginary), and **Path** (Destruction / Hunt / Erudition / Harmony / Nihility / Preservation / Abundance / Remembrance / Elation).
- Characters and light cones are automatically synced from the [StarRailRes](https://github.com/Mar-7th/StarRailRes) community repository via a weekly GitHub Action.
- The **Trailblazer** is tracked per **path form** — Destruction, Preservation, Harmony, Remembrance, and Elation are each their own roster entry (e.g. "Trailblazer (Harmony)"), so every form keeps its own level, traces, light cone, and relics.

### Tracking Features

#### Portrait (Trailblazer forms)

| Field        | Description                                                                                                                                                                                          |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Portrait** | **Stelle** / **Caelus** toggle, shown only on Trailblazer form cards. Purely cosmetic — it switches the card portrait and the form's avatar in party slots (untracked forms use the Stelle default). |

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
| **Light Cone**       | Select equipped light cone from ~170 available options, filtered to the character's Path (equipping is path-locked in game). |
| **Light Cone Level** | Light cone level (1–80).                                                                 |
| **Superimposition**  | Superimposition rank (S1–S5).                                                            |

#### Light Cone Build Preferences

Rank the light cones you want for each character, separately from the relic build preferences:

- **Ranked list** of preferred light cones (first choice on top), edited in a dedicated **Light Cones** dialog opened from the card's **Edit Preferences** button. The picker offers the same path-filtered options as the equip selector.
- The card's **Preferences** section shows a **preference strip**: up to 5 light cone icon tiles with `#1`, `#2`, … rank badges and `>` between them; longer lists collapse into a `+N` overflow tile that opens the editor. Tiles are display-only — tapping one reveals its name caption; equipping still happens in the picker.
- A **match badge** on the card's light cone line shows where the equipped cone ranks in the list (`#1`, `#2`, … or `Off-build`), coloured by rank — first choice reads full teal, lower ranks step toward rust.

#### Card Summary

Every collapsed card shows the same two summary lines beneath the stat chips (`Lv`, `Traces ✓/✗`, `Relics n/6`), so cards stay a uniform height:

1. **Light Cone line** — the cone's icon, name, `Lv`, `S` rank, and the match badge above; a dash when nothing is equipped.
2. **Relic line** — a digest of equipped relic sets with piece counts (e.g. "Genius 4 · Salsotto 2"), using short set names; a dash when no relics are equipped.

#### Build Preferences

Define your ideal build for each character:

- **Preferred main stats** per slot (Body / Feet / Sphere / Rope), with ordered priority.
- **Preferred sub-stats** with ordered priority list.
- **Operators** between preferences: `>` (strictly greater priority), `>=` (equal or next), `OR` (equally preferred).
- **Comments** — free-text notes per character.

#### Build Score

The tracker automatically scores each character's build **0–100%**, shown as an S / A / B / C / D grade badge on the card (S 90+, A 70–89, B 50–69, C 30–49, D below 30). The score has two sides:

**Relic score** — how well the equipped relics match the relic build preferences:

- **Set contribution:** 35% — graded match of the preferred 4-piece relic set (head/hands/body/feet) and 2-piece planar set (sphere/rope).
- **Main stat contribution:** 30% — per-slot main match averaged over all six slots (Head/Hands fixed mains always match; an empty preference chain is treated as don't-care).
- **Sub-stat contribution:** 35% — per-slot sub match normalized against the **best legal relic** for that slot (the achievable substat pool, excluding the slot's own main stat, top 4).
- Matches are weighted by the priority order and operators defined in build preferences.

**Light cone term** — where the equipped light cone ranks in the light cone preferences: `#1` scores 1.0, each rank below steps down by 0.25 with a floor of 0.25 (so any listed cone always beats off-build), and an off-build or missing cone scores 0. Light cone level and superimposition never affect the score.

**Blend** — when both sides are active the build score is **75% relic score + 25% light cone term**. An empty light cone list is don't-care (relic score alone); no relic preferences or no relics equipped drops the relic side (light cone term alone); when neither side has data no badge is shown.

- Characters can be **sorted by build score** to quickly identify who needs improvement.

#### Favorites

- Pin characters as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by character name, element, or path using [Fuse.js](https://fusejs.io/).
- **Sort** roster by build score (default) or alphabetically.

#### Party Management

- **Create, edit, and delete** named parties.
- Each party holds up to **4 characters** with assigned slot positions.
- Parties support custom **names**, **notes**, **tier** ratings, and a **favorite** toggle.
- **One Trailblazer per party** — once any Trailblazer form is in the lineup, the other forms disappear from the member picker (a game rule: only one path form can be fielded at a time).
- Party slot avatars follow each form's Stelle / Caelus portrait choice.
- Parties are stored per user profile in the database.

---

## Zenless Zone Zero

**Route:** `/zenless-zone-zero`

### Agent Roster

- **60 playable agents** from the game — 47 S-Rank and 13 A-Rank.
- Each agent has **name**, **Specialty** (Attack / Stun / Anomaly / Support / Defense / Rupture, with newer specialties such as Armorer carried through verbatim), and **Attribute** (Physical / Fire / Ice / Electric / Ether, plus the sub-attributes newer agents introduce — Frost, Auric Ink, and others).
- Agents, W-Engines, and Drive Disc suits are synced weekly from the [Enka.Network store](https://github.com/EnkaNetwork/API-docs) via a GitHub Action. Bangboos come from the HoyoLab wiki API, reconciled against the [Zenless Zone Zero Fandom wiki](https://zenless-zone-zero.fandom.com/) so entries HoyoLab hides are still listed.

### Tracking Features

#### Level & Progression

| Field          | Description                                                                                                                                                                                                                                  |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Level**      | Track agent level (1–60).                                                                                                                                                                                                                    |
| **Mindscape**  | Mindscape Cinema rank (M0–M6) — the agent's duplicate axis, one rung per extra copy.                                                                                                                                                         |
| **Core Skill** | Cumulative enhancement ladder **A → F** (A is the first, cheapest rung; F the maximum). Each rung is a prerequisite of the next; deselecting the active rung returns to unenhanced (`—`) — the Core Passive itself is always active in game. |

#### Skills

| Field      | Description                                                                                                                              |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Skills** | Aggregate progression 0–2: `0` not started, `1` all five combat skills at the base Lv. 11 cap, `2` pushed to Lv. 12 with Hamster Cage Passes. |

Edited via a two-option segmented row (**Lv11** / **Pass Lv12**), the same shape as P5X's skill progress. The **Pass Lv12** option carries the in-game Hamster Cage Pass icon. Stage 1 is the **Pass-gated** state, shown as a **Gated** chip with the Hamster Cage Pass icon on the card (the icon's alt text names the item); stage 2 shows "Skills ✓"; untouched agents show no chip. Per-skill levels are not tracked. A **Pass-gated** filter chip (with the same icon) narrows the view to Pass-gated agents.

#### W-Engine

| Field              | Description                                                                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **W-Engine**       | Select the equipped W-Engine from the 100-engine catalog (S / A / B rarities), filtered to the agent's specialty — an off-specialty engine loses its passive in game. |
| **W-Engine Level** | Engine level (0–60; engines start at 0).                                                                                                               |
| **Phase**          | Phase rank (P1–P5).                                                                                                                                    |

**W-Engine preferences** mirror HSR's light cone preferences: a **ranked list** edited in a dedicated **W-Engines** dialog (same specialty-filtered options as the equip picker), a **preference strip** on the card (up to 5 icon tiles with `#n` rank badges, a `+N` overflow tile, tap for the name caption), and a **match badge** on the card's W-Engine line (`#1`, `#2`, … or `Off-build`).

#### Drive Discs

Full disc tracking across **6 slots**:

| Slot | Main Stat                                                                                              |
| ---- | ------------------------------------------------------------------------------------------------------ |
| 1    | Fixed (HP).                                                                                            |
| 2    | Fixed (ATK).                                                                                           |
| 3    | Fixed (DEF).                                                                                           |
| 4    | Variable (CRIT Rate, CRIT DMG, ATK%, Anomaly Proficiency, HP%, DEF%).                                  |
| 5    | Variable (ATK%, PEN Ratio, Physical / Fire / Ice / Electric / Ether DMG Bonus, HP%, DEF%).             |
| 6    | Variable (ATK%, Impact, Anomaly Mastery, Energy Regen, HP%, DEF%).                                     |

Each disc records:

- **Disc suit** it belongs to, from the 30-suit catalog.
- **Main stat** type (fixed for slots 1–3, variable for 4–6).
- Up to **4 sub-stats** from 10 types (ATK, ATK%, CRIT Rate, CRIT DMG, PEN, Anomaly Proficiency, HP, HP%, DEF, DEF%); a disc's own main stat is excluded from its sub-stat options.

Disc editing uses the canonical two-tab modal (**Equip Discs** / **Build Preferences**). In the equip tab, a slot's stat controls stay dimmed until a suit is chosen, and a variable slot's sub-stats until its main stat is set. The card shows a 6-cell slot grid with suit icons, and its second summary line is a suit digest with piece counts (e.g. "Chaos 4 · Swing 2").

#### Build Preferences (Discs)

- **Preferred 4-piece suit** and **preferred 2-piece suit** dropdowns — the two may be the same suit, in which case six pieces of that suit score a full set.
- **Main stat preferences** per variable slot (4 / 5 / 6), with ordered priority chains.
- **Substat preferences** with an ordered priority list.
- **Operators** between preferences: `>` (strictly greater), `>=` (equal or next), `OR` (equally preferred).
- **Comments** — free-text notes per agent.

The card's **Target Build** readout shows the chosen suits, per-slot main chains, sub chain, and comments.

#### Build Score

Scored **0–100%** with an S / A / B / C / D grade badge, on the same shape as HSR:

**Disc score** — **set** 35% (4-piece pick graded over 4 pieces, 2-piece pick over 2), **main stat** 30% (per-slot match averaged over all six slots; fixed slots 1–3 always match; an empty chain is don't-care), **sub-stat** 35% (per-slot match normalized against the best legal disc — the achievable pool minus the slot's main, top 4).

**W-Engine term** — the equipped engine's rank in the preference list: `#1` scores 1.0, each rank down −0.25 with a floor of 0.25; off-build or no engine scores 0. Engine level and Phase never affect the score.

**Blend** — **75% disc score + 25% W-Engine term** when both sides are active; a lone active side takes the whole score; no badge when neither has data.

- Agents can be **sorted by build score**.

#### Favorites

- Pin agents as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by agent name, specialty, or attribute.
- **Sort** roster alphabetically, by level, or by build score.
- **Pass-gated** filter chip — show only Pass-gated agents (see Skills).

#### Party Management

- **Create, edit, and delete** named parties.
- Each party holds **3 agents** (Agent 1–3) with assigned slot positions.
- Each party also has a **Bangboo** companion slot, picked from the 41-Bangboo catalog (S / A ranks) rather than the agent roster. It is stored on the party itself, not as a member.
- The member picker searches by name, specialty, or attribute; agent slots are accented by attribute.
- Parties support custom **names**, **notes**, **tier** ratings, and a **favorite** toggle.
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
- Three **filter facets**:
  - **Resonance** — **Not started** (level 0), **In progress** (level 1–14, not yet 15). One-of-two.
  - **Euphoria** — **Not started**, **In progress** (stage 1–3). Only arcanists with Euphoria match. One-of-two.
  - **Psychube** — **None equipped**, **Under Lv 60**, **Under A5**. **None equipped** is exclusive with the other two, which intersect freely.

---

## Neverness to Everness

**Route:** `/neverness-to-everness`

### Esper Roster

- **26 playable espers** (including both Zero variants merged), across S-Rank and A-Rank rarities.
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
- **Mindscape Core eligibility** (which Thieves have a Mindscape Core on the global server) comes from [Lufelnet](https://lufel.net)'s global character table in the same weekly run. Newly eligible Thieves are listed in the auto-PR for review against the patch notes.

### Tracking Features

#### Investment

| Field         | Description                                 |
| ------------- | ------------------------------------------- |
| **Level**     | Track Thief level (1–100). The live cap is 80, raised to 90 and 100 by Mindscape Core Advancement; a level above the Thief's cap is kept and flagged with ⚠, never clamped. |
| **Awareness** | Duplicate rank (A0–A6), segmented buttons.  |

Each field renders a compact stat chip on the card, colored along the shared investment gradient.

#### Skill Progress

| Field              | Description                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| **Skill Progress** | Ordered progression 0–2: `0` not started, `1` all skills at the Lv8 incense cap, `2` Rose Lv10 max. |

Edited via a two-option segmented row (**Lv8** / **Rose Lv10**). Stage 2 gates behind stage 1 by construction — the ordered value makes invalid combinations unrepresentable (previously two coupled booleans). Stage 1 is the **rose-gated** state (skills wait on Everlasting Incense, drawn in game as a golden rose), shown as a **Gated** chip with the Everlasting Incense icon on the card; stage 2 shows "Skills ✓". The **Skills · Rose-gated** filter chip (with the same icon) narrows the view to rose-gated Thieves.

#### Mindscape

| Field         | Description                                                                                                    |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| **Mindscape** | Ordered progression 0–3: `0` not started, `1` Outer half maxed (Inner pending), `2` Inner common-material nodes done, waiting on the rare **Venus Gem** (Venus-gated), `3` whole tree maxed. Each stage gates behind the previous one. |

Edited via a three-option segmented row (**Outer** / **Inner** / **Venus**); **Venus** carries the in-game Venus Gem icon. The card chip reads **MS O** at stage 1, **Gated** with the Venus Gem icon at stage 2, and **MS ✓** at stage 3, mirroring the Skills rose gate.

#### Mindscape Core

| Field              | Description                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Mindscape Core** | Ordered progression 0–5: none, Activated, Advancement 1 (level cap 90), Advancement 2 (level cap 100), Amplification 1, Amplification 2. |

Shown only for Thieves the catalog marks eligible. Edited via a five-rung cumulative row (**Act** / **Adv 1** / **Adv 2** / **Amp 1** / **Amp 2**, full stage names on hover). The card shows a `Core n` chip (`Core ✓` at Amplification 2) after the Mindscape chip. Lowering Core progress never changes the stored level.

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
- **Sort** roster alphabetically, by level, or by revelation score.
- Five **filter facets** in the roster toolbar, one row per progression area, in the card summary's order:
  - **Weapon** — **Sub-5★** (weapon rarity below 5★), **Under Lv 80** (weapon below Lv 80).
  - **Mindscape** — **No Outer** (not started), **Inner pending** (Outer done, Inner not started), **Venus-gated** (waiting on the Venus Gem, shown with its icon).
  - **Core** — **Not activated** (eligible, Mindscape Core not started), **Unfinished** (eligible, Activated through Amplification 1). Thieves without a Mindscape Core never match.
  - **Revelations** — **Open slots** (fewer than 5 cards equipped), **No build** (no revelation Target Build set).
  - **Skills** — **Under Lv 8** (skills not started), **Rose-gated** (skills at Lv8, Rose Lv10 not yet done; shown with the Everlasting Incense icon).
- Mindscape, Core, and Skills chips are one-of within their row.
- Active chips combine with **AND**. A single active chip shows its own empty message (e.g. "No thieves with open revelation slots."); two or more show "No thieves match the active filters."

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

## Chaos Zero Nightmare

**Route:** `/chaos-zero-nightmare`

### Combatant Roster

- **40 playable combatants** (5★ and 4★) from Super Creative's roguelike deck-builder.
- Each combatant has **name**, **class** (Striker / Vanguard / Ranger / Hunter / Psionic / Controller), and **attribute** (Passion / Order / Justice / Void / Instinct). Faction is carried in the catalog but not surfaced.
- Combatants and Partners are synced weekly from [CZN Meta Decks](https://cznmetadecks.com/characters), which publishes the game's own unit data and transparent art: combatant portraits and face crops, and Partner icons cut from the same art (older Partner icons came from [Prydwen.gg](https://www.prydwen.gg/chaos-zero-nightmare/)). Memory Fragment sets come from Prydwen.gg; units the source does not list yet come from hand-curated overlay seeds.

### Tracking Features

#### Level & Progression

| Field            | Description                                                                                                                   |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Level**        | Combatant level (1–62: the base cap of 60 plus 2 from Unconscious Awakening). The per-combatant cap itself is not tracked.    |
| **Manifest Ego** | Duplicate rank 0–6, shown as **T0–T6**.                                                                                      |
| **Potential**    | A single **Potential Fully Unlocked** toggle for the whole Potential tree (the HSR traces shape); individual nodes are not tracked. |

#### Partner

The Partner is the weapon analog — a gacha support unit assigned to one combatant whose passive is active only while its class matches the combatant's.

| Field              | Description                                                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Partner**        | Select the equipped Partner from the 51-Partner catalog (3★ / 4★ / 5★), filtered to the combatant's class. An equipped off-class Partner stays listed so a stored value is never hidden. |
| **Partner Level**  | Partner level (1–60).                                                                                                                                        |
| **Manifest Ego**   | Partner duplicate rank 0–4, shown as **T0–T4**.                                                                                                              |

**Preferred Partners** is a ranked list edited inline on the card (the same class-filtered options as the equip picker), and the card's Partner line carries a **match badge** (`#1`, `#2`, … or `Off-build`) for the equipped Partner's rank in that list.

#### Memory Fragments

Full tracking across **6 slots**, each with an in-game type name:

| Slot | Type        | Main Stat                                                                                                                |
| ---- | ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| I    | Shock       | Fixed (Flat ATK).                                                                                                        |
| II   | Suppression | Fixed (Flat DEF).                                                                                                        |
| III  | Denial      | Fixed (Flat HP).                                                                                                         |
| IV   | Ideal       | Variable (Critical Chance%, Critical Damage%, ATK%, HP%).                                                                |
| V    | Desire      | Variable (ATK%, Passion / Order / Justice / Void / Instinct Damage%, HP%).                                                |
| VI   | Imagination | Variable (ATK%, Ego Recovery, HP%, DEF%).                                                                                 |

Each piece records:

- **Set** it belongs to, from the 23-set catalog (16 four-piece sets, 7 two-piece sets — a set is one or the other, never both).
- **Main stat** (fixed for slots I–III, variable for IV–VI).
- Up to **4 sub-stats** from 11 types (Flat ATK, ATK%, Critical Chance%, Critical Damage%, Extra Damage%, Damage over Time%, Ego Recovery, Flat HP, HP%, Flat DEF, DEF%); a piece's own main stat is excluded from its sub-stat options.

Fragment editing uses the canonical two-tab modal (**Equip** / **Build Preferences**). In the equip tab, a slot's stat controls stay dimmed until a set is chosen, and a variable slot's sub-stats until its main stat is set. The card shows a 6-cell slot grid with set icons (the slot's Roman numeral when empty) and a set digest line with piece counts; clicking a cell opens the editor anchored to that slot.

#### Build Preferences (Fragments)

- **Target-set composition** — three **Set** selects that together describe the six-slot target. Each select offers only sets whose piece count fits the budget left by the others (6 minus the pieces already chosen) and hides sets already picked, and a select is disabled once nothing fits — so `4 + 2`, `2 + 2 + 2`, a lone 4-piece, or `2 + 2` are all expressible. Order is display order only.
- **Main stat preferences** per variable slot (IV / V / VI), with ordered priority chains.
- **Substat preferences** with an ordered priority list.
- **Operators** between preferences: `>` (strictly greater), `>=` (equal or next), `OR` (equally preferred).
- **Comments** — free-text notes per combatant.

The card's **Target Build** readout shows one badge per targeted set in composition order, the per-slot main chains, the sub chain, and comments.

#### Build Score

Scored **0–100%** with an S / A / B / C / D grade badge, on the same shape as ZZZ:

**Fragment score** — **set** 35% (`Σ min(count_i, pieces_i) / 6` over the targeted sets, so a 4-piece set is worth 4/6 and a 2-piece set 2/6; surplus pieces never count), **main stat** 30% (per-slot match averaged over all six slots; fixed slots I–III always match; an empty chain is don't-care), **sub-stat** 35% (per-slot match normalized against the best legal piece — the shared pool minus the slot's main, top 4).

**Partner term** — the equipped Partner's rank in the preference list: `#1` scores 1.0, each rank down −0.25 with a floor of 0.25; off-build or no Partner scores 0. Partner level and Manifest Ego never affect the score.

**Blend** — **75% fragment score + 25% Partner term** when both sides are active; a lone active side takes the whole score; no badge when neither has data.

- Combatants can be **sorted by build score**.

#### Favorites

- Pin combatants as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by combatant name, class, or attribute.
- **Sort** roster alphabetically, by level, or by build score.
- **Filter facets**:
  - **Level** — **Under Lv 60**, **Awakening** (Lv 60–61, Unconscious Awakening pending). One-of-two.
  - **Not attained** — Potential not yet fully unlocked (a single chip).
  - **Partner** — **None equipped**, **Under Lv 60**, **Off-build**. **None equipped** is exclusive with the other two, which intersect freely.
  - **Fragments** — **Open slots**, **No build**.

#### Party Management

- **Create, edit, and delete** named parties.
- Each party holds **3 combatants** (Combatant 1–3) with assigned slot positions.
- Party slots and the combatant picker show a **face crop** of each combatant rather than the full-body roster portrait.
- Parties support custom **names**, **notes**, **tier** ratings, and a **favorite** toggle.
- Parties are stored per user profile in the database.

---

## Silver Palace

**Route:** `/silver-palace`

### Character Roster

- **20 playable characters** (5★ and 4★) from Elementa's detective action RPG, as of launch.
- Each character has **name**, **Reactor Attribute** (Ignis / Glacies / Fulmen / Gravitas / Radiatio / Alba / Ferrugo), and **Identity** (Hero / Guardian / Outlaw / Victim / Saviour / Witness). Combat Style is carried in the catalog but not surfaced.
- The catalog is **curated, not fetched**: characters and Motives are entered by hand in seed files and the catalog is generated from them (see [Data Architecture](Data-Architecture#silver-palace-data-update-no-workflow)). A new character or Motive ships as a normal PR that edits the seed.
- The **Detective** is one roster entry with two portraits. An **Avatar** control on the card (Male / Female) chooses which one the card, the party slot, and the party picker show. It appears only on a character that has more than one portrait, and it has no "none" option: until a choice is made, the first portrait is shown.

### Tracking Features

#### Level & Progression

| Field      | Description                              |
| ---------- | ---------------------------------------- |
| **Level**  | Character level (1–80).                  |
| **Psyche** | Duplicate rank 0–6, shown as **P0–P6**.  |

#### Motive

The Motive is the weapon analog: one Motive per character, whose passive is active only while the Motive's Identity matches the character's.

| Field            | Description                                                                                                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Motive**       | Select the equipped Motive from the 71-Motive catalog (3★ / 4★ / 5★), filtered to the character's Identity. An equipped off-Identity Motive stays listed so a stored value is never hidden. |
| **Motive Level** | Motive level (1–80).                                                                                                                                                                     |
| **Rank**         | Motive refinement rank 1–5, shown as **R1–R5**.                                                                                                                                          |

**Preferred Motives** is a ranked list edited inline on the card (the same Identity-filtered options as the equip picker), and the card's Motive line carries a **match badge** (`#1`, `#2`, … or `Off-build`) for the equipped Motive's rank in that list.

#### Implements

Implements are the gear: four slots (**Head**, **Neck**, **Secondary Weapon**, **Accessory**), each holding a piece from one of 17 Implement sets. A piece's stats are fixed by its set and slot, so only the set is tracked per slot. The set bonus needs all four pieces of one set.

- The card shows a **slot grid** of the four set icons and a **digest** of the equipped sets by short name and count.
- Tapping a slot opens the **Implement editor** on that slot: a set picker per slot, and **Set Fill**, which equips one preferred set in all four slots at once.
- **Preferred Sets** is a ranked list, and **Build Comments** holds free-text notes.
- The card carries a **match badge** against the preferred list: `#1`, `#2`, … when all four slots hold a preferred set, `Off-build` when they hold a complete set that is not preferred, and a partial count otherwise. With no preferred sets there is no badge.

There is no build score: an Implement has no rolled stats to grade.

#### Favorites

- Pin characters as **favorites** to keep them at the top of the roster list.

#### Search & Sort

- **Fuzzy search** by character name, Reactor Attribute, or Identity.
- **Sort** roster alphabetically or by level (highest first).
- No filter chips yet.

#### Party Management

- **Create, edit, and delete** named parties.
- Each party holds **4 characters** with assigned slot positions.
- Party slots and the character picker show the portrait chosen with the Avatar control.
- Parties support custom **names**, **notes**, **tier** ratings, and a **favorite** toggle.
- Parties are stored per user profile in the database.

---

## Digimon Virtual Pets

**Route:** `/digimon`

The first **collection** tracker: instead of a gacha roster it tracks physical virtual pets you own, want, or are keeping an eye on. There are no parties, equipment, or scores — the second view is **Completion** rather than Lineups. It lives under the **Collections** section of the home page and game switcher.

### Product Catalog

- **43 products** with **89 variants**, across seven lines — Digital Monster, Pendulum, Digivice, D-3, D-Ark, Xros Loader, and Vital Bracelet.
- A **Product** is one release (e.g. "Digital Monster Ver.20th", "Digivice -25th COLOR EVOLUTION-") with a **name**, **line**, **series**, and **release year** (its earliest variant's year).
- Each product lists its **Variants** — the colourways and regional editions — each with a **colourway** name, **release year**, **region**, and picture.
- Scope is the modern era: **2010 onward**. The 1997–2000s originals are deliberately out.
- The catalog is **curated, not fetched**: a hand-maintained seed is the source of truth, with release dates, version lists, colourways, and product images taken from [Wikimon](https://wikimon.net/) (CC BY-SA 3.0). A sync mode prints a drift report against Wikimon for a human to fold in; it never writes. Variant images are uploaded to ImageKit by the same script, which runs on manual dispatch only.

### Tracking Features

#### Ownership Model

| Term          | Meaning                                                                                                                                                                                                                     |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Copy**      | One physical unit of a variant you hold. Copies have no identity (no price, date, or serial) — only a **count per condition**.                                                                                              |
| **Condition** | **Sealed** (shrink-wrap intact, never opened), **Boxed** (opened, box and inserts kept), or **Loose** (device only). Sealed > boxed > loose in completeness; a sealed copy is the only one that cannot be played.             |
| **Wishlist**  | A per-variant "I want this" flag, independent of ownership — a variant can be owned and still wanted (the card only shows the wishlist marker while no copy is held).                                                        |
| **Ownership** | Derived per product, never stored: **Owned** when any variant holds a copy, else **Wishlist** when any variant is wishlisted, else **Interested** (tracked with nothing set — a reminder to look at it).                     |
| **Playable**  | A variant with at least one **opened** copy (boxed or loose); a product is playable when any variant is. This, not ownership, gates game progress — a sealed-only collector owns the product but cannot run its game.        |

Adding a product to your collection records interest only; copies and wishlist flags are set afterwards in the product editor.

#### Product Card

- **Line** badge, and summary chips for **ownership** (Owned / Wishlist / Interested), **variants owned / total**, **copy count** (when any), and **release year**.
- A **variant dot line** — one dot per variant: `●` holds a copy, `◐` wanted but none held, `○` nothing.
- The card picture is the first variant you own, otherwise the first catalog variant.
- Once the product is playable and has a progress guide, the header shows an **overall progress %** badge and the summary gains **one bar per progress track**.
- **Notes** — free text per product (where it came from, box contents, mods).
- A **Manage** button opens the product editor; variants and progress are never edited inline.

#### Product Editor

A tabbed dialog: a **Variants** tab followed by one tab per progress track.

- **Variants** — per variant, a **Sealed / Boxed / Loose** stepper trio for copy counts and a **Wishlist** toggle. Each variant shows its region and year.
- **Track tabs** are disabled until some copy is playable. When a product is owned but every copy is sealed, the Variants tab says "Open a copy to track progress."

#### Progress Guides

A product's in-game checklist, hand-written once per product from the device and its manual (Humulos's guides inform the transcription but are never fetched). Currently the Digivice -25th COLOR EVOLUTION- has one.

- A guide is a set of **tracks** (e.g. **Partners**, **Map**), each split into **groups** (a partner's evolution line, an island) of checkable **items**.
- Items can carry a **hint** shown beside the label (e.g. "Wins: 15", "Boss: Shellmon · Ep. 1–2").
- Items can **require** other items: checking an item pulls in its prerequisites automatically; unchecking drops everything that depended on it.
- The overall percentage is chosen per guide — either the **mean of the track percentages** (so a long map list cannot drown a short partner list) or the plain **done-over-all-items** ratio.
- Progress is kept, not cleared, if the product later stops being playable.

#### Completion View

The second view. An overall row plus one row per product line, each showing **products owned / total** with a percentage bar, and beneath it **variants owned / total** and the **copy count**. Only actual copies count — wishlist and interested products do not.

#### Favorites

- Pin products as **favorites** to keep them at the top of the collection.

#### Search & Sort

- **Fuzzy search** by product name, line, series, or variant colourway.
- **Sort** collection alphabetically or by release year.
- No filter chips.

---

## Shared Features

### Authentication Gate

- Unauthenticated users see a **selection page** with game cards.
- Clicking a game card without being logged in triggers **Google Sign-In** with a redirect back to the selected game tracker.
- A **"Requires Login"** badge is shown on game cards for unauthenticated users.

### Tracker Modality

Every tracker is either a **roster** (live-service gacha rosters — entities, builds, lineups) or a **collection** (physical collectibles with ownership and completion). The home page renders one titled section per modality — **Live-Service Rosters** and **Collections** — and the game switcher groups its dropdown the same way. Within a section, trackers appear in a fixed order: the ones played most first, with publisher pairs (the two HoYoverse games) kept adjacent.

### Game Switcher

- A dropdown menu in the navbar allows **quick switching** between trackers, grouped by modality with the current tracker marked.
- Includes a **"Back to Selection"** link to return to the selection page.
- The switcher is **only visible** on tracker pages (hidden on the selection page).

### Filter Chips

- Games declare **filter chips** as data (currently ZZZ, R1999, P5X, and CZN). Each chip is a predicate over the tracked entity — a progression or item-gate bottleneck. Chips may be grouped into labelled **facets**: a `one` facet is radio-style (one member at a time); an `any` facet toggles freely, except a chip marked **exclusive** (e.g. **None equipped**) clears its siblings and is cleared by them.
- A **summary bar** under the roster search always shows a **Filters** button (with the active count), one removable **pill** per applied chip, and **Clear**. Removing a pill or clearing applies immediately.
- **Filters** opens the **filter editor** dialog holding the facet matrix. Toggles there change only a draft — the roster behind the dialog does not move. The footer previews "{n} of {total} match" (respecting the search term) and offers **Reset** (clears the draft), **Cancel** (or Esc / backdrop; discards the draft), and **Apply** (commits the draft in one step). Opening or closing the editor never shifts the card grid. On screens 600px wide or narrower, facet labels stack above their chips.
- Rare-item gate chips (P5X Rose-gated / Venus-gated, ZZZ Pass-gated) show the in-game item's icon in the editor, on summary pills, and on the matching card chip. Each game declares its gate items in a small table (`src/pages/<game>/gateItems.ts`, mirrored by `scripts/lib/<game>-items.mjs`); the data update script uploads the icons.
- Active chips combine with **AND**. Each chip has its own tooltip and, when it is the only active chip, its own "no match" message; with two or more active the message is the generic "No {entities} match the active filters."
- Chips take the game's accent colour.

### Projection Stability

Editing a card never makes it jump or vanish under your hand:

- Changes you make to the **projection** — applying the filter editor, removing a summary pill, clearing filters, the search term, the sort mode — apply immediately. Toggles inside the open filter editor touch only its draft.
- Changes you make to an **entity** — a slider, a stepper, an equipment edit — are deferred. A card that no longer matches an active chip becomes a **held card**: it dims, desaturates, and wears a ghost tag naming the first failed filter ("no longer matches Pass-gated", or "no longer matches Mindscape · No Outer" for a chip in a labelled facet), but stays fully interactive. A held card that matches again simply returns to normal.
- The card is **released** — re-sorted or evicted with an exit animation — at a release point: committing the card's edit view (the ✓ collapse), closing an equipment editor modal, or toggling the favorite star (a completed intent, so it reorders instantly). Any projection change, view switch, or reload releases every card at once.

### Build Priority

Every roster tracker (all eight live-service games, not Digimon) has a third tab, **Priority**, beside Roster and Lineups. It answers "who should I grind for today?" by turning party tiers into an ordered to-do list.

- **Who is listed** — only tracked characters that are a member of at least one party and still have unfinished investment. A character in no party is not listed, and a finished character drops off. Party companion picks (ZZZ Bangboo) are not members.
- **Priority tier** — a character's tier is the best tier of any party holding it: **S+**, **S**, **A**, **B**, then **Untiered** (a party with no tier) last. Change a party's tier and its members move groups; nothing else is stored.
- **Gaps** — each game declares the investments that count as unfinished, such as level, skills, equipment equipped, equipment level, and equipment build score. Each open gap shows as a chip with the current value. An empty equipment slot counts as one gap, not also as its level.
- **Never a gap** — ranks raised by duplicate copies, for the character (portrait, eidolon-style ranks, mindscape, ego, psyche, awareness, awakening) and for its equipment (superimposition, phase, forge, rank, amplification).
- **Item-gated rungs are gaps** — a skill or mindscape rung waiting on a rare item (P5X Everlasting Incense / Venus Gem, ZZZ Hamster Cage Pass) stays open and its chip carries the item icon, so you can see it cannot be farmed today.
- **Build score** — in the five scoring games (HSR, ZZZ, CZN, N2E, P5X) the score gap stays open until the build grades **A** (70 or more), the **equipment pass grade**. Gear at A or S is good enough and is no longer called out; the score badge on the card still shows the real grade. A character with no build preferences has no score gap. The pass grade is one setting for every game, `EQUIPMENT_SCORE_PASS_GRADE` in `src/config/thresholds.ts`.
- **Silver Palace sets** — Silver Palace has no build score. Its Implements gap is open while a slot is empty, and its set gap is open until all four slots hold the first preferred set. The pass grade does not apply to it.
- **Two targets stop short of the maximum** — CZN level closes at the base cap of 60 (the last two levels come from Unconscious Awakening), and R1999 resonance closes at 10, the recommended stop.
- **Order** — by tier, then fewest open gaps first (closest to done), then favorites, then name. Each row shows its rank, portrait, name, gap chips, and the parties that gave it its tier.
- **Read-only** — the view edits nothing. Tapping a row switches to the Roster view with the search set to that character's name; its card appears collapsed and then expands into edit mode on its own. Collapse it and it stays collapsed.
- **Empty states** — with no parties yet the view says to create one in the Lineups tab; when every party member is finished it says there is nothing left to build.

### Grind Brief

The roster landing view of every roster tracker opens with a **Grind Next** strip above the cards: up to three party members to farm for next, so the answer is visible without opening the Priority tab.

- **Farmable gaps only** — each open gap has a kind. **Finite** gaps end at a known target (levels, skills, filling slots). **RNG** gaps are farmable but open-ended (a build score below the pass grade, the Silver Palace set). **Blocked** gaps cannot be farmed today: nothing equipped in a slot, or a rung waiting on a rare gate item. The brief drops blocked gaps, and drops a character whose gaps are all blocked. The Priority tab still lists them.
- **Order** — by priority tier, then characters with finite work before those with only RNG work, then fewest farmable gaps, then favorites, then name.
- **Rows** — each row shows the tier, portrait, name, and farmable gap chips. Tapping a row opens that character's card for editing, as a Priority row does. **All priorities** switches to the Priority tab.
- **When it hides** — under a search term or an active filter, in the other views, and while parties are loading or failed to load. With no parties, or nothing farmable, it shows nothing.

### Loading and Error States

- Every loading surface — checking sign-in, loading the roster or collection, loading parties — shows the shared animated **loading indicator** (a three-dot spinner with a status label), never an empty box.
- A failed load renders a dedicated **error state** — a warning glyph, a cause-neutral message ("Couldn't load your roster."), and a **Retry** button — never an empty-state message. The roster's Retry recovers both the roster and its parties after a shared outage; the parties tab's own Retry reloads parties alone.
- Failed saves, deletes, and favorite toggles surface as **toasts**, and a party editor stays open if its save fails.
- A crash or failed chunk load inside a tracker page shows the same error surface with a **Reload** action instead of a blank page.

### Debounced Saves

- All changes are **batched and debounced** (1-second window) before being written to the database.
- A **"Saving..." toast** indicator is shown while saves are in flight.
- A **`beforeunload` guard** warns users if they attempt to leave the page with pending saves.

### Responsive Design

- The UI uses a **dark theme** with custom CSS.
- Layout adapts for different screen sizes using CSS Grid and Flexbox.
