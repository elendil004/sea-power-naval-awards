# Worked examples

The scenarios are fictional. Each example shows the in-game facts, the decision, the ini output, and the rationale.

---

## Example 1: surface action under missile attack, 1985 (Bronze Star with combat V)

**In-game facts**
- 1985, Western Pacific, an active war with Soviet forces.
- The player commands a four-ship surface action group from the flagship.
- Mission win condition: destroy the enemy missile cruiser group. The script guarantees that the enemy launches an anti-ship missile salvo at the group.
- Whether any ship is hit varies between playthroughs.

**Decision**
- **Not valor:** the commander directs the battle and doesn't commit a singular personal act at personal risk.
- **Meritorious combat achievement:** the commander was under fire, and a single decisive engagement is Bronze Star territory.
- **Era:** 1985 falls in the 1974–1991 gap, but the Bronze Star carried the combat V for meritorious service with direct combat hazard throughout 1941–2016, so the V is authorized. No "C".
- **Write to the floor:** don't claim "without loss". Do claim the salvo (scripted) and the destruction of the cruiser group (the win condition).

**Output**
```ini
Devices=GoldStar|CombatV
CitationDate_en=14 June 1985
CitationSignatureName_en=John Lehman
CitationText_en=For meritorious achievement in connection with combat operations against the enemy on {Date} while serving as Commander, {TaskForceName}. Facing a coordinated anti-ship missile attack by a superior enemy cruiser force, {CommanderRank} {CommanderName} skillfully maneuvered and fought the surface action group, directing the defense of the formation against the incoming salvo while pressing the attack. Under this determined leadership, the group closed and destroyed the enemy cruiser force, removing a grave threat to allied shipping in the region. {CommanderRank} {CommanderLastName}'s bold actions, keen judgment, and steadfast dedication to duty reflected great credit upon {Self} and were in keeping with the highest traditions of the United States Naval Service. The Combat Distinguishing Device is authorized.
```

**Rationale**
- **Upgrade to the Silver Star** only if the mission scripts a personal act of gallantry, such as the flagship closing to gun range under fire to cover a crippled ship.
- **Downgrade to the Navy Commendation Medal with V** if the engagement was a minor skirmish.
- **Era:** the device statement is the period form [period practice, unverified].

---

## Example 2: the decisive battle as a unit award (Navy Unit Commendation, combat)

**In-game facts**
- 1985. Three missions over five days.
- The task force breaks an enemy blockade, and every mission is mandatory.
- The flagship varies with the player's purchases, so the award cites the task force staff.

**Decision**
- **Heroism as a team, short of a Navy Cross for every member:** that is the Navy Unit Commendation, combat.
- **The cited unit:** the task force (the staff wears it as the cited unit). Not a single ship, because the ships vary.

**Output** (unit awards print in caps on stock certificates. The text is shown here in mixed case for readability, so convert it to caps when pasting.)
```ini
CitationIssuance_en=The Secretary of the Navy takes pleasure in presenting the
CitationRecipient_en={TaskForceName}
CitationText_en=For outstanding heroism in action against enemy forces during operations to break the enemy blockade of the islands. The personnel of {TaskForceName} fought a series of sustained engagements against enemy surface, submarine, and air forces over five days, defeating each attack in turn and reopening the sea lanes to allied reinforcement. Operating far from support and against a numerically superior enemy, the task force maintained the initiative throughout and accomplished every assigned mission. By their aggressive fighting spirit, tenacity, and unfailing devotion to duty, the officers and enlisted personnel of {TaskForceName} reflected great credit upon themselves and upheld the highest traditions of the United States Naval Service.
```

**Rationale**
- **The standard opening is altered:** it uses "during operations to..." because `{Date}` is a single date and the period spans five days. If the creator can hard-code real dates, use "from 12 June 1985 to 16 June 1985".
- **Upgrade to the Presidential Unit Citation** only for a brief, Navy Cross-level action against overwhelming odds.

---

## Example 3: end of campaign (Legion of Merit, no device, 1985)

**In-game facts**
- The campaign end. The commander led a task group-sized force across an eight-mission war.
- Mission 5 already awarded a Silver Star.

**Decision**
- **Award level:** a sustained command of "lesser though considerable responsibility" at sea makes it the Legion of Merit. If the force was a fleet-scale carrier task force, use the Distinguished Service Medal instead.
- **Era:** a 1985 Legion of Merit **cannot carry the combat V** (it was suspended 1974–1991). No device.
- **Duplicate recognition:** don't retell the mission 5 action.

**Output**
```ini
CitationText_en=For exceptionally meritorious conduct in the performance of outstanding service as Commander, {TaskForceName}, during combat operations against the enemy in the Western Pacific. Assuming command of a small force in the opening hours of the war, {CommanderRank} {CommanderName} rebuilt it into a capable task force, restored allied control of the island chain, and carried the fight to the enemy across eight successive operations. {CommanderRank} {CommanderLastName}'s sound tactical judgment, careful husbanding of limited forces, and close coordination with allied naval and air units were critical to the success of the campaign. This officer's exceptional professionalism, dynamic direction, and unwavering dedication to duty reflected great credit upon {Self} and were in keeping with the highest traditions of the United States Naval Service.
```

---

## Example 4: auditing an existing block (stock Pacific Strike Meritorious Unit Commendation)

**The creator pastes:**
- `CitationIssuance_en=The President of the United States of America takes pleasure in presenting the`
- `CitationText_en=EXTRAORDINARY HEROISM IN ACTION AGAINST ENEMY FORCES ... FROM 25 JUNE 1985 TO 31 OCTOBER 1985. ...`

**Findings:**
1. **Wrong presenting authority.** The Meritorious Unit Commendation is presented by the Secretary of the Navy. Use "The Secretary of the Navy takes pleasure in presenting the".
2. **Wrong level of language.** "Extraordinary heroism" is the Presidential Unit Citation bar (Navy Cross-equivalent). The Meritorious Unit Commendation opens "For valorous achievement from (date) to (date)" in combat, or "For meritorious achievement..." out of combat. Either rewrite the opening, or, if the action really was extraordinary heroism, make it a Presidential Unit Citation instead.
3. **Missing closing.** Add the Meritorious Unit Commendation closing with "credit", not "great credit".
4. **Rack order.** Precedence 80 puts it above the Navy Unit Commendation (85), but the real order is the Navy Unit Commendation first. Swap the numbers.
