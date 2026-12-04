# Disclaimer

> [!CAUTION]
> ## Modifying Guild Wars 2 through any third party software is not supported by ArenaNet nor by any of its partners.
> ## You are using this addon at your own risk.

> [!IMPORTANT]
> This addon only adds information to a tooltip. It does not automate any actions and makes no network requests.
> It does hook into the running game client to do so. See ArenaNet's
> [Third Party Program Policy](https://help.guildwars2.com/hc/en-us/articles/360013625034-Policy-Third-Party-Programs).
> If you believe this addon violates that policy, please [create an issue](../../issues) in this repository.
>
> The source code is not public. This repository only provides releases.

## To ArenaNet

### Please reach out to us by [creating an issue](../../issues) for concerns, takedown requests or review requests for the codebase.

---

![Latest release](https://img.shields.io/github/v/release/breakbarcc/nutrition-stats?style=for-the-badge&labelColor=%23131519&color=%230F79AA)
![Downloads](https://img.shields.io/github/downloads/breakbarcc/nutrition-stats/total?style=for-the-badge&labelColor=%23131519&color=%230F79AA)

# Nutrition Stats

Shows food stats in the guild storage: hover a guild feast and its duration and bonuses appear right in the game's
own tooltip.

![Guild storage tooltip of Cilantro Lime Sous-Vide Steak with its nourishment stats](images/guild-storage-tooltip.webp)

## Installation

1. Install [Nexus](https://raidcore.gg/Nexus).
2. Download the latest `nutrition_stats.dll` from the [Releases](../../releases) page.
3. Place it in `<Guild Wars 2>/addons` and enable **Nutrition Stats** in Nexus.

## Features

- Adds a "Nourishment" section to the tooltip of guild feasts under **Guild → Storage → Consumables**.
- Follows the game's text language: English, German, French and Spanish. Other languages show English.
- Updates the open tooltip when you switch languages with the "switch language" key.
- No extra windows and no settings.

## How it works

The addon looks up a few functions of the game client in memory and appends the stats to the description of the
guild storage tooltip while the game is running. The stats come from a built-in table based on the
[Guild Wars 2 Wiki](https://wiki.guildwars2.com/) in the respective languages; where no German wiki page exists, the
values are translated from English.

## Limitations

- Only the guild storage is supported, not the inventory, bank or material storage.
- Only feasts contained in the built-in table get additional information.
- A game update can break the addon. If it cannot find the game functions it needs, it stays inactive until a new
  version is released. This check cannot rule out every problem after an update; if the game becomes unstable, remove
  the DLL.
