# Writing a personal decoration citation (SECNAV M-1650.1, Appendix 2E)

## Structure (Air Medal and above)
1. **Introduction**
   - Living recipient: "The President of the United States takes pleasure in presenting the (AWARD NAME) to"
   - Posthumous: "The President of the United States takes pride in presenting the (AWARD NAME) posthumously to"
   - Then rank, name and service, centered, in caps. An unrestricted Navy officer takes two lines: "CAPTAIN JOHN A. SMITH" / "UNITED STATES NAVY". A Marine's second line is "UNITED STATES MARINE CORPS".
   - Then "for service as set forth in the following" and "CITATION:".
   - **In Sea Power the game prints this frame** from the ribbon block's `CitationIssuingBody_en`, `CitationIssuance_en`, `CitationAwardName_en` and `CitationRecipient_en` keys. `CitationText_en` starts at the opening sentence (step 3).
2. **Subsequent award** (if any), after the award name: "(Gold Star in lieu of the Second Award)".
3. **Opening sentence:** mandatory standard wording, see the table below.
4. **Body:**
   - The first sentence of the body names the recipient. If the billet wasn't in the opening sentence, include it here.
   - Describe the duty, the accomplishments or the heroic act, and the personal attributes shown. The account must clearly justify **this** level of award. Impact may be described.
   - The smallest unit named is a ship, squadron or company. Name the unit exactly once at the precision needed (only one "DECATUR"), and don't list the chain of command above it.
   - **No new facts:** everything must come from the evidence. For the game, that means only what the mission guarantees.
5. **Closing sentence:** one of two forms, never mixed (see below).
6. **Device statement** (if any), on its own line after the closing.
7. **Signature:** "For the President," then the awarding authority's title.

## Format rules
- **Air Medal and above:**
  - one paragraph (the Distinguished Service Medal uses three)
  - at most 23 lines of 12-point Courier, about 230–280 words
  - mixed case
- **Commendation and Achievement Medals:** a combination citation/certificate.
  - ALL CAPS, at most 8 lines, about 80–110 words
  - introduced by "FOR" rather than "The President..."
  - signed "For the SECRETARY OF THE NAVY"
- **All awards:**
  - **No jargon, acronyms or abbreviations.** No classified information. No bold, italics or underline.
  - Dates are written day month year: "12 December 1985".

## Standard opening sentences (Table 18 and Table 21)
| Award | Opening |
|---|---|
| Medal of Honor | "For conspicuous gallantry and intrepidity at the risk of his life above and beyond the call of duty..." |
| Navy Cross | "For extraordinary heroism..." |
| Distinguished Service Medal | "For exceptionally meritorious service to the United States in a duty of great responsibility..." (2016+ with C: add "under combat conditions as...") |
| Silver Star | "For conspicuous gallantry and intrepidity in action..." |
| Legion of Merit | "For exceptionally meritorious conduct in the performance of outstanding service..." (2016+ with C: add "under combat conditions as...") |
| Distinguished Flying Cross | Non-combat: "For extraordinary achievement while participating in aerial flight..." With V: "For heroism while participating in aerial flight..." |
| Navy and Marine Corps Medal | "For heroism..." |
| Bronze Star (meritorious) | "For meritorious achievement (or service) in connection with combat operations against the enemy..." Where no formal enemy exists: "...in connection with operations involving conflict with an opposing foreign force..." |
| Bronze Star (valor) | "For heroic achievement in connection with combat operations against the enemy..." |
| Meritorious Service Medal | "For outstanding meritorious achievement (or service)..." |
| Commendation Medal | Non-combat: "Meritorious achievement (or service) while serving as..." Valor: "Heroic achievement..." Non-combat heroism: "Heroism while serving as..." (2016+ with C: "Meritorious achievement while under combat conditions as...") |
| Achievement Medal | "Professional achievement in the superior performance of his duties..." |

**Pre-2016 note:** the C opening did not exist. A pre-2016 meritorious-in-combat Commendation Medal used the meritorious opening with the combat V. See era-rules.md.

## Closing sentence: pick ONE form
**Form A, starting with the name:** "{CommanderRank} {CommanderName}'s [attribute], [attribute], and [adjective] dedication to duty reflected great credit on him and were in keeping with the highest traditions of the United States Naval Service."

**Form B, starting with the attributes:** "By his [attribute], [attribute], and [adjective] dedication to duty, {CommanderRank} {CommanderName} reflected great credit upon himself and upheld the highest traditions of the United States Naval Service."

The pronoun differs by form: "on him" in Form A, "upon himself" in Form B.

- **"great credit"** for Air Medal and above (awards in the President's name).
- **"credit"** (not "great") for the Commendation and Achievement Medals.
- **Service endings:**
  - Marine: "...highest traditions of the Marine Corps and the United States Naval Service."
  - Army or Air Force: "...highest traditions of the United States Armed Forces."
  - Foreign navy: "...highest traditions of the naval service." (lowercase)
- **Pronouns:** use the game's `{Self}` token for the reflexive ("reflected great credit upon {Self}"). Form B ("By his...") still needs a possessive the game has no token for. For a commander of either sex, use Form A with `{CommanderRank} {CommanderLastName}'s`, which needs no possessive pronoun.

## Attributes (Table 19)
**Attribute pairs:**
- courage under fire
- bold actions, decisive actions
- exceptional professionalism
- distinctive contributions
- initiative
- dynamic direction
- superb guidance
- wise judgment, keen judgment
- determination
- perseverance

Also seen in practice: "superb leadership", "tactical acumen".

**Adjective before "dedication to duty":** complete, total, selfless, unwavering, unswerving, steadfast, loyal.

Match the attributes to the act: valor awards take "courage under fire" or "bold actions", and command service takes "dynamic direction" or "superb guidance".

## Device statements (on their own line after the closing)
- **2016+:** "The V device for valor is authorized." / "The combat conditions C device is authorized." / "The remote impact R device is authorized."
- **Before 2016:** see era-rules.md. The period form is "The Combat Distinguishing Device is authorized." That wording comes from period practice, not the 2019 manual, so verify it against an older manual if one is available.
- **Commendation and Achievement certificates:** the device goes in parentheses under the award name: "(WITH V DEVICE FOR VALOR)".

## Billet wording for a task force commander
- "as Commander, Task Force SEVENTY-SEVEN"
- "as Commander, Surface Action Group"
- "as Commanding Officer, USS [SHIP]" (only if the story makes the commander the flagship's CO as well)

Spell out the task force numbers in caps. The game's `{TaskForceName}` token gives the creator's name for the force, so check how it will read in the sentence.
