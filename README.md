# Sea Power Naval Awards: a Claude skill

A [Claude](https://claude.ai) skill for content creators building campaigns for **Sea Power: Naval Combat in the Missile Age**. Describe what the task force commander did in a mission (the ships, the fight, the date) and Claude will:

- **pick the award that real US Navy rules would give.** The levels run from Combat Action Ribbon to Navy Cross, and include unit commendations.
- **check the award against your campaign's year.** For example, it catches a 2016 "C" device on a 1985 medal, a Meritorious Service Medal before 1969, or a combat V on a Legion of Merit in 1974–1991.
- **write the citation in official Navy format.** It uses the standard opening and closing sentences and no acronyms, and comes back as a ready-to-paste `CitationText_en=` line using the game's `{CommanderRank}`, `{CommanderName}`, `{TaskForceName}` and `{Date}` tokens.
- **explain its choice:** why this award, what would earn the next one up, and anything you must make true in the mission so the citation doesn't claim something the player may not have done.

It is built from SECNAV M-1650.1, the *Navy and Marine Corps Awards Manual* (2019), cut down to what matters for a task force commander and corrected for the Cold War era.

## Install

### Claude (web or desktop app)
1. Download this repository: click the green **Code** button, then **Download ZIP**, and unzip it.
2. Inside you'll find a folder named `sea-power-naval-awards`. Zip **that folder itself** (right-click it, then **Compress** or **Send to > Compressed folder**). The zip must contain the folder, not loose files.
3. In Claude, go to **Customize > Skills**, click **+**, then **Create skill > Upload a skill**, and choose your zip.
4. Code execution must be on (Settings > Capabilities).

See Anthropic's guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code
Copy the `sea-power-naval-awards` folder into `~/.claude/skills/`.

## Use
Ask in plain language, for example:

> My Sea Power campaign is set in June 1985. In mission 3 the player's four-ship surface action group fights off a Soviet missile cruiser group and has to sink it to win. What award should the commander get, and write the citation.

Paste the ribbon's existing block from your `commander_settings.ini` if you have it. The output will match its format exactly.

## Limits
- **US Navy and Marine Corps awards only.** The game's Japanese and Australian citation variants are not covered.
- **Some period wording isn't confirmed.** The 2019 manual doesn't settle a few Cold War details, such as the exact pre-2016 wording of the combat V statement. The skill flags these instead of guessing. Corrections from an older SECNAVINST 1650.1 are welcome.
- **The ini format is learned from game build v0.9.x.** If a game update changes it, paste your current file and the skill will follow it.

## License
MIT for the skill text. The excerpts from SECNAV M-1650.1 are a US Government work in the public domain.

*Not affiliated with the US Navy, the Department of Defense, or the developers of Sea Power.*
