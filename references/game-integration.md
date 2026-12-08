# Sea Power file integration

These keys and tokens were checked against the stock Pacific Strike task-force campaign (`StreamingAssets\original\campaigns\pacific-strike-task-force\`) and a published user campaign, at game build v0.9.x (late 2026). If the creator supplies their own `commander_settings.ini`, mirror it, because game updates may change keys.

## How an award is wired
1. **`commander_settings.ini` → `[TaskForceRibbons]`:** `RibbonIds=` lists every ribbon ID the campaign uses, pipe-separated. A ribbon whose ID isn't listed here won't work.
2. **`commander_settings.ini` → `[Ribbon_<id>]`:** one block per ribbon. It holds the art, the stripes, the devices, and the whole citation certificate.
3. **`campaign.ini` mission block:** `TaskForceModeRibbonAwards=` lists the awards to fire when that mission is completed.
   - Example: `TaskForceModeRibbonAwards=combat_action_ribbon|navy_cross,US|navy_cross,Japan`
   - A `,Nation` suffix limits that award to commanders of that nation (`US`, `Japan`, `Australia`, `UK`). Without a suffix, everyone gets it.
4. **`[MissionRewards]`** in `commander_settings.ini` is bookkeeping only. It doesn't grant anything.

## Commander facts the stock files set
- **Starting rank:** `CommanderStartingRankLevel=6`, which is a US Captain (O-6). Rank levels map to `[OfficerRanks]` (US: 1 = Ensign up to 10 = Admiral).
  - The Achievement Medal (O-4 and below) is wrong for this commander, even though the stock campaign awards it.
  - The Combat Action Ribbon is valid while the commander is at O-6 or below.
- **Selectable nations:** `CommanderNations=US|Japan|Australia|UK`. Non-US commanders see the `CitationTextJapan_en` or `CitationTextAustralia_en` variant, or get nation-specific ribbons through the `,Nation` filter.

## Ribbon block keys (`[Ribbon_<id>]`)
| Key | Meaning / what to write |
|---|---|
| `Type=` | One of these (seen in stock):<br>`PersonalDecoration`, `UnitAward`, `CombatAction`, `ServiceAward`, `CampaignAward`, `AlliedDecoration`, `AlliedCommendation`, `IndividualAward` |
| `Precedence=` | Sort order on the rack. A lower number ranks higher. Stock values: Navy Cross 10, Distinguished Service Medal 15, Silver Star 20, Bronze Star 30, Commendation Medal 40, Achievement Medal 50, Combat Action Ribbon 60, Presidential Unit Citation 70, Meritorious Unit Commendation 80, Navy Unit Commendation 85, Navy Expeditionary Medal 90.<br>**Stock bug:** the real order is Presidential Unit Citation, then Navy Unit Commendation, then Meritorious Unit Commendation. The Navy Unit Commendation should rank above the Meritorious Unit Commendation, so give it a lower number. Slot new awards to real precedence: Legion of Merit between the Distinguished Service Medal and the Bronze Star (Silver Star 20, then Legion of Merit about 25), Meritorious Service Medal about 35, Navy and Marine Corps Medal about 28. |
| `Name_en=` | Period-correct name (see era-rules.md). |
| `ImagePath=`, `MedalImagePath=` | Ribbon and medal/certificate art. Stock art exists for the ribbon IDs in the stock rack. Point at `campaigns/pacific-strike-task-force/art/...` to reuse it. **A new award (for example the Legion of Merit) needs art.** |
| `StripeColors=`, `StripeWidths=` | Pipe-separated stripe definition for the ribbon. |
| `CitationSealImagePath=` | The seal on the certificate (stock: `dept_of_the_navy_seal_embossed.png`). |
| `Devices=` | Allowed devices, pipe-separated. Stock: `GoldStar`, `CombatV`, `BronzeStar`, `Bar`, `Sakura`, `SilverRosette`.<br>Use `GoldStar` for personal decorations and `BronzeStar` for unit, campaign and service awards. **Add `CombatV` only where the award could carry the V in the campaign's year** (era-rules.md). The stock Achievement Medal lists `CombatV`, which is wrong for 1974–1991. |
| `CitationIssuingBody_en=` | Header: "The United States of America" or "Department of the Navy". |
| `CitationIssuance_en=` | The line that leads into the award name (see the table below). |
| `CitationTitle_en=` | Optional extra title line. |
| `CitationAwardName_en=` | The award name as printed on the certificate. |
| `CitationAuthority_en=` | Usually `To`. |
| `CitationRecipient_en=` | `{CommanderRank} {CommanderName}` for personal awards. **Use `{TaskForceName}` for unit awards.** |
| `CitationDate_en=` | A fixed date string, "16 November 1985". Make it the period's approval date, at or after the mission date. |
| `CitationSignatureName_en=`, `CitationSignatureTitle_en=` | The signing official. **Use the Secretary of the Navy in office on that date** (table in era-rules.md). |
| `CitationText_en=` | **The citation body only.** The game prints the frame (issuing body, issuance, award name, recipient), so start with the standard opening sentence, not "The President...takes pleasure". |
| `CitationTextJapan_en=`, `CitationTextAustralia_en=` | The variant shown to a Japanese or Australian commander. Keep the facts and swap the closing ("...reflected great credit upon the Japan Maritime Self-Defense Force..."). |
| `Description_en=` | Optional short description. |
| `CitationType=Custom` + `CitationTemplatePath=` | A custom XAML certificate template (stock uses this for UK awards). |
| `ReferenceSource=`, `SourceUrl=`, `AssetSourceUrl=`, `AssetCredit=` | Documentation only. |

Other languages repeat the `_en` keys with `_ja`, `_cn`, `_ru`, `_de`, `_es`, `_fr`, `_ko`, `_vn` suffixes. Missing languages fall back (assumed). Write only `_en` unless asked.

## Recommended `CitationIssuance_en` by award (period-style)
| Award | CitationIssuingBody_en | CitationIssuance_en |
|---|---|---|
| Navy Cross, Silver Star, Distinguished Service Medal, Legion of Merit, Bronze Star, Navy and Marine Corps Medal | The United States of America | This is to certify that the President of the United States of America has awarded the |
| Meritorious Service Medal, Navy Commendation Medal, Navy Achievement Medal, Combat Action Ribbon | Department of the Navy | This is to certify that the Secretary of the Navy has awarded the |
| Presidential Unit Citation | The United States of America | The President of the United States takes pleasure in presenting the |
| Navy Unit Commendation, Meritorious Unit Commendation | Department of the Navy | The Secretary of the Navy takes pleasure in presenting the |

**Stock bug:** the stock Navy Unit Commendation and Meritorious Unit Commendation have the President presenting them. The manual has the Secretary of the Navy present both.

## Tokens (all seen in stock files)
| Token | Filled with |
|---|---|
| `{CommanderRank}` | the commander's current rank title ("Captain") |
| `{CommanderName}` | the commander's full name |
| `{CommanderLastName}` | the commander's surname. Use it for the second mention, as real citations do ("Captain Smith's...") |
| `{Commander}` | rank and name together (used in stock Commendation and Achievement Medal text; inferred) |
| `{Self}` | a reflexive pronoun, as in "reflected great credit upon {Self}" (inferred from stock use). It lets the closing avoid a hard-coded "himself" |
| `{TaskForceName}` | the task force's name |
| `{Date}` | the mission or award date, as in "on {Date}" |

**Write the body around the tokens:**
- First mention: "{CommanderRank} {CommanderName}"
- Later mentions: "{CommanderRank} {CommanderLastName}"
- Closing: "upon {Self}"

## Text rules for ini values
- **One line per value.** No line breaks inside a citation.
- **Never use a semicolon inside a value.** Full-line `;` comments are fine.
- **Plain ASCII punctuation in `_en` text** (straight quotes, hyphens).
- **Case:**
  - **Commendation Medal, Achievement Medal and unit awards:** ALL CAPS, per the stock certificates (and the manual for the medals).
  - **Higher personal awards:** mixed case.

## Full block template (personal decoration)
```ini
[Ribbon_legion_of_merit]
Type=PersonalDecoration
Precedence=25
Name_en=Legion of Merit
ImagePath=campaigns/<campaign-id>/art/ribbons/legion_of_merit_ribbon.png
MedalImagePath=campaigns/<campaign-id>/art/medals/legion_of_merit_citation.png
CitationSealImagePath=campaigns/pacific-strike-task-force/art/medals/dept_of_the_navy_seal_embossed.png
Devices=GoldStar
CitationIssuingBody_en=The United States of America
CitationIssuance_en=This is to certify that the President of the United States of America has awarded the
CitationAwardName_en=Legion of Merit
CitationAuthority_en=To
CitationRecipient_en={CommanderRank} {CommanderName}
CitationDate_en=16 November 1985
CitationSignatureName_en=John Lehman
CitationSignatureTitle_en=Secretary of the Navy
CitationText_en=For exceptionally meritorious conduct in the performance of outstanding service as Commander, {TaskForceName}, ...
CitationTextJapan_en=...
CitationTextAustralia_en=...
```
For a new ID, also add it to `RibbonIds=` and to a mission's `TaskForceModeRibbonAwards=`.

## Mission design hooks to tell the creator
- **Write to the floor:** the citation is the same for every player, so gate any specific claim on an objective the mission requires.
- **Purple Heart or damage-dependent awards:** `TaskForceModeRibbonAwards` fires on completion with no condition (no conditional key seen in stock). A damage-dependent award needs the story to make the damage certain.
- **Duplicate recognition:** an end-of-campaign period award shouldn't retell an action already decorated.
- **One Combat Action Ribbon per operation.** A second firing adds a gold star, which is legitimate only for a separately designated operation.
