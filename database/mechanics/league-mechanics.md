# League Mechanics (core in 0.5.x)

> Sources: [Fextralife Endgame Guide](https://pathofexile2.wiki.fextralife.com/Endgame_Guide), [Mobalytics league guides](https://mobalytics.gg/poe-2/guides), official patch notes.

Core-in-Atlas mechanics (0.5.x): **Abyss, Breach, Ritual, Expedition, Delirium, Fate of the Vaal, Runes of Aldur**, plus **Trials** and Azmeri content.

```mermaid
flowchart TD
    BR["Breach"] --> TE["Breach Domains — Tul & Esh"] --> XK["Xesht key"]
    RI["Ritual"] --> KM["King in the Mists"] --> RN["Rite of the Nameless (5 chained maps)"]
    AB["Abyss"] --> DE["Abyssal Depths — 3 Lightless bosses"] --> KU["Kulemak's Invitation → Vessel of Kulemak"]
    SE["Trial of the Sekhemas"] --> ZA["Zarokh, the Temporal"]
    CH["Trial of Chaos"] --> TM["The Trialmaster"]
    CI["Citadels (Stone/Copper/Iron) → Crisis Fragments"] --> AA["Burning Monolith — Arbiter of Ash"]
    DL["Delirium — Simulacrum (7 waves)"] --> OM["Omniphobia"]
    TO["Origin Tower / Fortress"] --> AD["Arbiter of Divinity"]
```

## Breach

- Interact with a hand/claw; kill monsters fast to extend a timed expanding zone (progress bar since 0.5; 100% = **stabilised Breach** spawning **Vruun, Marshal of Xesht**).
- Rewards: Breach Splinters (combine into Breachstones), **Hiveblood/Wombgifts** used at the **Genesis Tree** to craft rings/amulets/belts/currency and Breachstones.
- **Breach Domains** (Hives/Sky Hives/Fortresses) with Tul & Esh dropping the Xesht key. Monastery of the Keepers region grants Breach Atlas points.

## Ritual

- Activate altars, kill all waves, earn **Tribute** to buy rewards — endgame Ritual rewards are **exclusively Uniques or Omens**.
- Unaffordable items can be **deferred for 15% of price** (10% + 5% fee) and return later.
- Unspent tribute buys an audience with **King in the Mists**; **Rite of the Nameless** chains 5 maps of escalating Rituals for the pinnacle key.
- Omens are Ritual's crafting currency — see [crafting/omens.md](../crafting/omens.md). Caer Tarth region (Aoife storyline).

## Expedition → Runes of Aldur

- Legacy Expedition: runestones/explosive chains around Remnants, detonate, kill unearthed waves; vendors Rog/Gwennen/Tujen/Dannig sell gear gambling for **Artifacts**; Logbooks → Grand Expeditions with bosses.
- In 0.5.0 Expedition was **reworked into Runes of Aldur** and became core from Act 4 onward (0.5.5: available in Standard); the **Recombinator was removed** in 0.5.0.

## Runes of Aldur (0.5.0 league, now core)

- Each area contains an **Ezomyte Remnant** — choose a combo of **Runes/Currency**, fight Rune-empowered waves; bigger combos (2–10 slots) = rarer rewards (e.g. Tempest+Lightning → Orb of Augmentation).
- Drops **Verisium** for **Runeforging** — see [crafting/runeforging.md](../crafting/runeforging.md).
- 150+ socketable Runes, Runic Alloys crafting, 30+ new monster types; dedicated Atlas tree added 0.5.4.

## Abyss

- Walk fissure cracks spawning enemies/troves; seals open an **Abyssal Pit** → boss or **Abyssal Depths** with **3 Lightless bosses** → **Kulemak's Invitation** → **Vessel of Kulemak** (Well of Souls → Abyssal Lich unlock).
- Rewards: **Gnawed Bones** (deterministic Desecration crafting), abyss jewels/uniques, Soul Cores-adjacent Augments.
- 0.5.5 added **Large Abyssal Ravines** (chained Abyss areas with a guaranteed final boss).

## Fate of the Vaal (0.4.0 league, now core)

- Ancient/Vaal **Beacons** in zones; build **Atziri's Temple** (Lira Vaal) room-by-room (rooms upgradeable to T4; Medallions; Infusers — Armourers/Blacksmiths/Arcanists/Catalysers — need ≥20% quality).
- **Vaal Cultivation Orb** rerolls Uniques. Pinnacle: **Queen Atziri**.

## Trial of the Sekhemas

- Roguelike floors where damage drains **Honour** (0 = fail); slot **Relics (Barya)** to scale difficulty/rewards.
- **4 floors**; reward caches (Royal=jewels, Hoarder=gold, Warrior=gear) and Time-Lost chests; pinnacle **Zarokh, the Temporal**.
- 0.5.5 added inherent modifiers at level 65+. Rogers (Nov 2026): Sekhemas upgrade missed 1.0, coming "fairly shortly after launch".

## Trial of Chaos

- **Doryani's device + Inscribed Ultimatums**; choose **Ordeals** (curses) for **Boons** and rewards; up to **10 chambers**.
- Trialmaster drops **Vaal Orbs** and **Soul Cores**. Major rework in 0.5.5 (Forbidden Rites).

## Wildwood / Azmeri

- Touch an **Azmerian Wisp** to gain a temporary buff; it then possesses/empowers a monster — killing it yields boosted rewards (**Talismans**, big rarity bonuses).
- Types: Primal (magic monsters), Wild (rarity/magic find), Vivid (rare modifiers); stacking buffs make empowered rares tanky.
- Ritual tablet + Atlas nodes increase spawns. Idols drop from possessed monsters. 0.5.x "Viridian Wildwood / Sacred Bloom" expansions reported `(unconfirmed)`.

## Delirium (core)

- Break mirrors → fog with progress bar; **Trial of Madness** spans the Atlas at 10–200% Deliriousness (capped at 100% in 0.5.5).
- **Simulacrum** = 7-wave encounter → Delirium pinnacle key (Omniphobia/Kosis).
- Rewards: Liquid/Potent/Ancient Emotions (jewel crafting, **Time-Lost Jewels**), Raven-Touched uniques.

## Conquerors of Wraeclast (1.0.0 league, 2026-12-08)

> Source: [official patch notes](https://www.pathofexile.com/forum/view-thread/4023062).

- Join **Varric** (officially confirmed in the GGG news post) and his mercenaries in a new endgame storyline to stop the awakening of the ancient **Blood Lord**: rescue allies, locate enemy fortifications, deploy troops, and lead your army.
- **Supply caches** are hidden throughout campaign areas; defeat the guards and bring supplies back to Varric to plan the next move.
- **70+ new points of interest** in the campaign for recruiting troops and unique quests.
- In endgame, work with Varric to establish a **stronghold** and join one of **three factions** (names not stated in notes `(unconfirmed)`), each with a distinct fortress style and unique troops.
- **Treasury crafting material**: found in captured castle vaults; used for **Reforging**, which replaces unwanted modifiers with random permanently **Fractured** modifiers (locked even after further crafting) — see [crafting/1-0-crafting.md](../crafting/1-0-crafting.md).
- **Commanders system**: assign troops and **Waystones** to commanders; armies clear Maps and return with rewards (delegated Atlas progression).
- **Server-wide faction war**: 100+ castles to assault league-wide; capturing castles grants benefits such as increased **Item Rarity**, unlocks special reward-modified Maps, and any held castle serves as an **Atlas launch point**.
- **Challenges**: first PoE2 challenge league. Completing 2/4/6/8 challenges awards pieces of the **Lordsworn Armour Set** (officially confirmed in the GGG news post); from the 1st challenge onwards and every challenge after, awards a piece of the **Conquerors of Wraeclast Totem** hideout decoration. Rewards exclusive to the league.
- Standard/Hardcore/SSF variants available; Hardcore variants are parented to their Standard Conquerors of Wraeclast equivalent (die in HC → continue in Standard Conquerors of Wraeclast, not global Standard).
