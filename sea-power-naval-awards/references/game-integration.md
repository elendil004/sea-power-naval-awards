# Sea Power file integration

Known from building a published task-force campaign (game v0.9.x, late 2026). The exact layout of a ribbon block in `commander_settings.ini` varies, so **always mirror an existing block** from the creator's file or the stock campaign (`StreamingAssets\original\campaigns\pacific-strike-task-force\`). Don't invent keys.

## Where awards live
- **`campaign.ini`:** each mission that grants awards lists them with `TaskForceModeRibbonAwards=id|id,Nation`. The award fires when the mission is completed.
- **`commander_settings.ini`:** holds the per-ribbon data, including the citation text keys:
  - `CitationText_en`: the default (US) citation.
  - `CitationTextJapan_en` and `CitationTextAustralia_en`: variants shown when the commander's nation is Japan or Australia. This skill writes US awards only, so leave these as they are unless the creator asks.
- `[MissionRewards]` in `commander_settings.ini` is bookkeeping only. It doesn't grant anything.
- **Ribbon and medal art** is referenced from the campaign's art. A new award type with no art in the game or the creator's mod won't display properly, so flag any recommended award without known art.

## Tokens the game substitutes in citation text
| Token | Filled with |
|---|---|
| `{CommanderRank}` | the player commander's current rank |
| `{CommanderName}` | the player commander's name |
| `{TaskForceName}` | the task force's name |
| `{Date}` | the award date (check the format the game produces in-game before writing "on {Date}") |

Use them where a real citation has the rank, name and date. Don't hard-code a rank: players may hold different ranks at different points in a campaign.

## Text rules for ini values
- **No semicolons.** The game cuts the line at `;` as a comment.
- Keep each citation on **one line** (a single `CitationText_en=` value) unless the creator's existing blocks show a multi-line or escaped-newline convention.
- **Plain ASCII punctuation:** straight quotes, no smart quotes or em dashes, since the game font may not render them.
- Check whether the stock citations include the "The President of the United States takes pleasure..." introduction or only the citation body. Match the stock convention so the in-game frame doesn't duplicate it.

## Output template (mark it **unverified** if the creator hasn't supplied a real block)
```ini
; --- [Award name] : [Mission / period] ---
; Rationale: see notes
CitationText_en=For [standard opening] ... {CommanderRank} {CommanderName} ... [closing sentence]
```
The `;` lines above are comments for the creator to read. Strip them if the creator's file has none. Never put a `;` inside the value.

## Mission design hooks to tell the creator about
- **Write to the floor:** the citation is the same for every player. Gate any specific claim ("sank the cruiser", "brought the damaged flagship home") on a mission objective or scripted event that must happen for the mission to complete. Otherwise leave it out.
- **Purple Heart or damage-dependent awards:** these need a way to award conditionally (separate mission outcomes or branches). Default completion awards can't check flagship damage.
- **Duplicate recognition:** if mission 5 gives a Silver Star for the battle, the end-of-campaign Legion of Merit or Distinguished Service Medal citation should cover the period without retelling that battle.
