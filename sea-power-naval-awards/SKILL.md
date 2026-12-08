---
name: sea-power-naval-awards
description: Writes authentic US Navy and Marine Corps award citations for Sea Power (Naval Combat in the Missile Age) campaigns. Picks the right ribbon or medal for what the task force commander actually did, checks it against the campaign's year, and outputs ready-to-paste commander_settings.ini citation text. Use when a Sea Power campaign creator wants to add, choose, check or write in-game awards, ribbons, medals or unit citations.
---

# Sea Power naval awards

Turns what happened in a Sea Power campaign mission (the ships, the commander, the fight) into an in-game award that follows real Department of the Navy rules. The source is SECNAV M-1650.1, *Navy and Marine Corps Awards Manual* (16 Aug 2019), cut down to the parts that matter for a task force commander, with period corrections for the Cold War.

## The game constraints that shape every award

- **The player is the task force commander**, an abstract officer, not a unit on the map. Personal awards go to that officer. The commander also wears any **unit award** earned by the flagship or the task force staff.
- **The commander starts as a Captain (O-6).** The stock setting is `CommanderStartingRankLevel=6`. That makes the Achievement Medal wrong and the Combat Action Ribbon valid, unless the campaign changes the starting rank.
- **Citation text is static.** Only tokens vary:
  - `{CommanderRank}`, `{CommanderName}`, `{CommanderLastName}` and `{Commander}` (the commander)
  - `{Self}` (reflexive pronoun)
  - `{TaskForceName}`, `{Date}`

  Nothing else changes with how the mission played out. So the citation may state only what is **guaranteed** whenever the award fires (see "Write to the floor" below).
- **The game draws the certificate frame.** Each `[Ribbon_<id>]` block in `commander_settings.ini` sets the issuing body, issuance line, award name, recipient, date and signature. `CitationText_en` is the **body only**.
- **Awards fire on mission completion,** from `TaskForceModeRibbonAwards=id|id,Nation` in campaign.ini. New ribbon IDs must also go in `RibbonIds=`. See `references/game-integration.md`.
- **One line per value, and no semicolons inside a value.** Use a comma or a period instead.

## Workflow

### 1. Get the in-game facts
Ask for anything missing, in one short batch:
- **Date and theater** of the mission or campaign (the year decides which awards and devices exist).
- **Was it combat?** An actual engagement with an enemy or opposing foreign force, or exercise/peacetime/humanitarian work? Did the commander's force come **under fire**?
- **The commander:** the assumed rank range (Captain? flag officer?), Navy or Marine Corps, and what is under command (a surface action group, a carrier group, a whole fleet task force).
- **What the mission guarantees on completion:** the win condition, any scripted events, and what can vary between playthroughs.
- **Where in the campaign the award sits:** a single mission, a multi-mission period, or the end of the campaign. Also ask what other awards the campaign already gives (duplicate-recognition rule).
- **The ribbon IDs in their campaign** (or the stock rack) and, if they have one, the existing `[Ribbon_<id>]` block. Otherwise use the template in `game-integration.md`.

### 2. Classify what is being recognized
Read `references/award-selection.md`. Pick one:
- **Valor:** a singular act of heroism (a day or a brief battle) in direct combat, with personal risk.
- **Meritorious achievement or service under combat conditions:** leadership and results while exposed to hostile action.
- **Meritorious, non-combat:** exercise, deterrence, crisis, or humanitarian work.
- **Non-combat heroism:** risking one's own life outside an engagement (rescue at sea, damage control after an accident).
- **Unit performance:** the ship or task force as a team (`references/unit-awards.md`).
- **Participation:** being there for a designated operation (`references/campaign-ribbons.md`).

### 3. Pick the level
Use the ladders in `references/award-selection.md`, and apply the commander limits:
- The Achievement Medal is for O-4 and below, so it doesn't fit a task force commander.
- The Combat Action Ribbon is for O-6 and below.
- The Distinguished Service Medal is the historical award for commanders of major task forces and fleets. The Legion of Merit is for lesser commands at sea.
- The Air Medal and Distinguished Flying Cross need the recipient on flight orders as aircrew, so they don't fit the commander.

**Hold the line on award inflation.** Superior performance of normal duties does not justify a decoration. A campaign that hands out a Navy Cross every mission reads as fake. The progression in `award-selection.md` shows a credible build across a campaign.

### 4. Check the era
Read `references/era-rules.md`. Then:
- Confirm the award existed on the mission date.
- Pick the period-correct device: pre-2016 awards carry the combat **"V"** (Combat Distinguishing Device), and never a "C" or "R".
- Use the period-correct name, for example "Navy Commendation Medal" before 19 August 1994.

Anything the 2019 manual can't settle is flagged there. Report the flag. Don't guess.

### 5. Write the citation
Follow `references/citation-format.md` (personal) or `references/unit-awards.md` (unit). It covers the introduction, the mandatory opening sentence for that award, the body, one of the two closing-sentence forms, and the device statement.

Adapt it for the game:
- **Write to the floor.** State only what is true whenever the award fires: the scripted events and the win condition. Leave out kill counts, ships saved, or losses that vary by playthrough, unless the award is gated on them.
- **Commander tokens:** use `{CommanderRank} {CommanderName}` for the first mention, `{CommanderRank} {CommanderLastName}` after that, and "upon {Self}" in the closing. Don't hard-code a rank or a pronoun.
- **Ship names:** all caps, with no "USS" and no hull number in the body (DECATUR). Spell out numbered units in caps (Destroyer Squadron NINE).
- **No acronyms, jargon or abbreviations** (spell out "surface-to-air missile"). No bold or italics.
- **Respect the length limits:**
  - Air Medal and above: one paragraph, 23 lines of 12-point Courier, about 230–280 words. The Distinguished Service Medal is written as three paragraphs.
  - Commendation Medal: the 8-line certificate, roughly 80–110 words, ALL CAPS on the real form.
  - Unit awards: up to 27 lines.
- **Name a real operation only if the scenario does.** Otherwise use the campaign's own fictional operation or exercise name, in caps (Operation PACIFIC TRIDENT).

### 6. Deliver
Give the creator:
1. **The ini block,** ready to paste:
   - the `CitationText_en` line, plus Japan and Australia variants if the campaign allows those nations
   - any frame keys that need changing: `CitationIssuance_en` (who awards it), `CitationDate_en` and `CitationSignatureName_en` (the Secretary of the Navy on that date), `Devices`, `Name_en`
   - for a ribbon not already in the campaign, the full `[Ribbon_<id>]` block, the `RibbonIds` entry and the `TaskForceModeRibbonAwards` line, with a note if the ribbon has no art.
   
   If the creator's existing block breaks a rule (wrong presenting authority, a V the year doesn't allow, an Achievement Medal for an O-6), say so.
2. **The rationale**, a few lines:
   - why this award and level
   - what about the mission would raise it to the next award up, or drop it a level
   - era notes, such as the device used or the period name
   - flags: anything assumed, anything the creator must make true in the mission, and any ribbon art that may not exist in game.

## Flagged maybes
- **Purple Heart:** possible only if the campaign can make the award depend on the flagship taking enemy damage and the narrative has the commander wounded. Mission-completion awards can't check that as far as is known. Offer it only as a scripted story award, and say so.
- **Non-US commanders:** the game has national citation variants (`CitationTextJapan_en`, `CitationTextAustralia_en`). This skill writes US Navy and Marine Corps awards only. For a foreign commander, say it is out of scope, or write a US award *to* a foreign officer (closing: "highest traditions of the naval service", lowercase, with the foreign service named).

## References
- `references/award-selection.md`: the decision ladders, commander limits, and campaign progression.
- `references/pmd-criteria.md`: criteria for each personal decoration (manual Appendix 2A, condensed).
- `references/citation-format.md`: citation rules, opening sentences, closings and attributes (manual Appendix 2E).
- `references/unit-awards.md`: Presidential Unit Citation, Navy Unit Commendation and Meritorious Unit Commendation, with format (manual Chapter 3).
- `references/campaign-ribbons.md`: the Combat Action Ribbon, expeditionary and service ribbons, and the Purple Heart.
- `references/era-rules.md`: effective dates, device history, period names, and the gaps.
- `references/game-integration.md`: the Sea Power file format and tokens.
- `references/examples.md`: worked examples.
