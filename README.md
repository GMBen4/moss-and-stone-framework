# Moss & Stone — Framework Edition

**v0.2.4 · Showcase-ready pre-release**

A community Foundry VTT implementation of Moss & Stone, built on the EZD6 rules engine. Framework Edition carries forward the original game mechanics and adds a customizable presentation layer. It has its own system ID, `moss-and-stone-framework`, and can be installed alongside the [original Foundry system](https://github.com/GMBen4/moss-and-stone-foundry).

## Features

- Adventurer, enemy, party, and item sheets, plus an Oracle tool.
- Path and species automation, Predator Rolls, Supplies and Safe Zones, Poison, Whisper Stones, Sammiches, and Tinker Tools.
- Combat and resource tracking, with optional Dice So Nice integration.
- Seven preset themes and a custom theme designer for supported sheets and chat cards.

## Installation

1. In Foundry VTT Setup, open **Game Systems → Install System**.
2. Paste the [v0.2.4 manifest URL](https://github.com/GMBen4/moss-and-stone-framework/releases/download/v0.2.4/system.json) into **Manifest URL** and select **Install**. While the repository is private, use the manual installation steps below.
3. Create a new world using the `moss-and-stone-framework` system. Keep existing original-edition worlds on their original system ID. This build has no automatic world migration.

For manual installation, download `moss-and-stone-framework-v0.2.4.zip` from the [v0.2.4 release](https://github.com/GMBen4/moss-and-stone-framework/releases/tag/v0.2.4) while signed in to an account with repository access. Extract the included `moss-and-stone-framework` folder into Foundry's user data directory under `Data/systems/`. Confirm that `Data/systems/moss-and-stone-framework/system.json` exists, then restart Foundry.

## Themes and accessibility

Open **Configure Settings → System Settings** in a Framework Edition world.

| Control | How it works |
| --- | --- |
| **Campaign Default Theme → Set Campaign Theme** | The GM selects a preset or custom theme. The designer sample previews changes locally. **Save** applies the default to players who inherit it. **Reset Woodland** restores the default palette in the designer. |
| **My Theme & Accessibility → Customize My Theme** | Players and GMs can follow the campaign theme or choose a personal preset or custom palette. **Live theme preview** lets players see drafts on supported open sheets and chat cards. **Save** keeps the preference and **Cancel** discards the draft. |
| **Custom theme** | Use the hue slider and color intensity slider to adjust the palette. Pick light or dark appearance and check the swatch, sample character sheet, and outcome indicators. |
| **Accessibility** | High contrast, 1–3 px borders, 14–20 px text, and green/red, blue/orange, or monochrome outcome colors are personal settings. They apply even when the player inherits the campaign theme. |

Some legacy dialogs and native Foundry controls have limited theme coverage.

## Compatibility and verification

- Foundry VTT generation 14 is required. The supplied manifest lists V14.369 as its verified build.
- The bundled Node tests cover palette contrast, settings registration, world inheritance, and personal overrides. Run them with `node --test tests/*.test.mjs`.
- This is a showcase-ready pre-release. Live installation and gameplay on V14.369 still require validation.

## Credits and permissions

The Foundry implementation is credited to Community Foundry Build. The [original Moss & Stone Foundry implementation](https://github.com/GMBen4/moss-and-stone-foundry) is maintained by GMBen4. The underlying [EZD6 rules engine](https://www.ezd6.com/) was created by Scotty “DM Scotty” McFarland.

Moss & Stone was created by Skrat, who has approved sharing this Foundry VTT implementation and has helped test it. The [official Moss & Stone beta](https://rpgtrader.com/products/11519/moss-and-stone-beta) is available on RPG Trader.

Moss & Stone game text and the bundled sheet-frame artwork remain subject to their respective rightsholders' terms. This package does not grant a separate license to redistribute those materials.
