# Changelog

## v0.2.5 — Official Moss & Stone v0.24: Core Mechanics

Pass 1 of the v0.24 rules-compliance roadmap.

### Rules
- Reworked Poison to use Poison Marks, once-per-day follow-up Poison Saves, scene-start Karma loss, and the three-day death clock.
- Removed the obsolete general Poison Bane.
- Tier 2 and Tier 3 Safe Zones cure Poison.
- Updated Supply shortage results to Starving, Fatigued, No Ammo, Damaged Equipment, Hollow, and Broken Spirits.
- Starving may stack; other duplicate shortage results reroll.
- Damaged Equipment now makes both enemy critical hits and critical confirmations succeed on 5+ when the affected Armor Save was already 6+.
- Tier 3 Safe Zones now provide 8 Supplies before applicable Saddle Bag bonuses.

### Foundry
- Added v0.24 Poison day/death state and updated character status text.
- Start New Scene now applies Poison Karma loss to Adventurers on the current scene.
- Oracle shows Poison Marks/Day and includes a GM-only Start New Scene control.
- Added one-time migration from v0.2.4 legacy Poison/Supply fields.
- Preserved Foundry V14.369 compatibility and existing GMBen Framework behavior.

### Migration mappings
- Hunger → Starving
- Faithless → Broken Spirits
- legacy Broken Spirits → Hollow
- legacy Terminal Poison → active Day 3 Poison state for rules-compliant resolution
