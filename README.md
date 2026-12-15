# ⚔️ Loot Chronicle

**Your collection. Your characters. Your farming checklist.**

![Version](https://img.shields.io/badge/Version-0.7.0_Beta-blue)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Free Windows application for manually tracking WoW mount and pet collections, farming attempts and legendary drops across multiple characters.

**[Download 0.7.0 Beta](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.7.0-beta)** · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

English | [Deutsch](README_DE.md) | [Español](README_ES.md)

## New in 0.7.0 Beta

- Added an offline, eight-topic guide covering setup, characters, mount targets, runs and drops, catalog drop chances, raid pets, legendaries and backups.
- Open the guide using **Guide**, **F1**, or the button in the version introduction.
- Added topic selection, Back/Next navigation and scrolling for smaller windows.
- The guide supports English, German and Spanish. Switching its language preserves the selected topic and leaves the rest of the app's language unchanged.
- Added **14 manually supplied mount drop chances**, displayed as fixed percentages per attempt in the mount list and selected mount's preview.
- Mounts without a valid recorded drop chance leave that area empty.
- Farming retains character and combined attempt counters, previous-attempt entries and separate obtained-drop tracking.
- Updated application and executable version information to **0.7.0 Beta**.

## Mount drop chances

The catalog shows manually supplied, fixed percentages per attempt. Values may differ between servers; they are not calculated from your attempt counts. The catalog retains 626 mounts and 78 raid pets.

| Mount | Chance per attempt |
|---|---:|
| Ashes of Al'ar | 1.9% |
| Astral Cloud Serpent | 1% |
| Blue Drake | 1% |
| Drake of the North Wind | 0.9% |
| Drake of the South Wind | 1% |
| Experiment 12-B | 2% |
| Fiery Warhorse | 0.9% |
| Armored Razzashi Raptor | 0.7% |
| Blazing Drake | 2% |
| Mimiron's Head | 9% |
| Pureblood Fire Hawk | 1% |
| Swift Zulian Panther | 1.09% |
| Invincible | 1% |
| Vitreous Stone Drake | 0.6% |

## Farming and legendary tracking

Expand a character to see your targets and check off completed attempts. Mark an item as obtained separately when it actually drops.

Choose the character farming each legendary. Initial targets are Thunderfury, Sulfuras, the Warglaives of Azzinoth and Thori’dal. Individual bindings and weapon drops are tracked separately.

This is drop/component tracking, not a complete crafting-material, quest or transmog-unlock tracker.

## Mount collection

Browse the catalog, mark mounts you own and use the star to select shared farming targets. Choose an expansion from Classic through Legion and optionally hide later content.

## Screenshots — 0.5.0 Alpha (previous interface screenshots)

### Farming overview

![Farming overview](screenshots/farming-overview-0.5.png)

### Legendary tracking

![Legendary tracking](screenshots/legendaries-0.5.png)

### Mount catalog

![Mount catalog](screenshots/mount-catalog-0.5.png)

## Getting started

1. Download **LootChronicle-0.7.0-beta-win-x64.zip** from the release Assets.
2. Extract the complete archive.
3. Open the included **v0.7.0-beta** folder and launch **LootChronicle.exe**.
4. Choose your language and expansion.
5. Add your characters and select mount farming targets.
6. Assign legendary targets to the character farming them.
7. Open Farming and start recording completed attempts.
8. Open **Guide** at the top left or press **F1** for the eight-topic introduction.

No installation is required. The .NET runtime is included. Extract the complete archive to retain the font license.

The release is a Windows x64 application built with .NET 10/WPF.

## Other features

- Automatic saving.
- Manual and automatic backups with restoration.
- Farming attempt statistics.
- Configurable reset times.
- Themes and font-size settings.
- Update checks.
- English, German and Spanish interface.
- Core features available offline.

## Manual tracking and personal data

Loot Chronicle is a standalone application, not an in-game addon. It does not automatically read game progress or lockouts, automate gameplay or require WoW account credentials.

Lockout information is calculated from your recorded attempts, catalog data and reset settings. Core features work offline; update checks and external links use an internet connection.

Before updating, create a backup. Personal data are stored separately from the executable in:

`%LOCALAPPDATA%\LootChronicle`

## SHA-256 — 0.7.0 Beta

These checksums identify the provided **LootChronicle-0.7.0-beta-win-x64.zip** package and its executable.

**LootChronicle.exe:** `ba7788800e67b110d67b0370d2a6effb1c9f7cde2e2b201f5441a208e1e44069`

**LootChronicle-0.7.0-beta-win-x64.zip:** `37e819ee8bad9266e83115fe1287f82620e2a8fc8d094e60d5ef564b778d32e3`

The executable inside the ZIP was checked against the standalone EXE. A VirusTotal report for this exact build has not yet been added. Rebuilding the application changes its hash.

## Public beta

Catalog errors, duplicate entries and incorrect farming information may remain. Please report incorrect entries through the application or community channels.

The expansion filter does not verify availability, drop rates or reset rules for every private server.

## Planned updates — not included in 0.7.0

- Android and iPhone companion apps.
- Optional PC/mobile synchronization through Azure.
- Continued local PC use without a cloud account.
- More legendary targets and improvements to component tracking.
- Further interface improvements and catalog corrections.

No release dates have been announced. Mobile apps and synchronization are not included yet. Toys are not part of the current roadmap.

## Feedback and support

[Join Discord](https://discord.gg/ZBUZF6MrjV), [report an issue](https://github.com/wroeder1984-sketch/LootChronicle/issues) or email **lootchronicle@gmail.com**.

Loot Chronicle is free. Donations are optional and do not unlock additional features.

[Ko-fi](https://ko-fi.com/lootchronicle) · [PayPal](https://paypal.me/lootchronicle)

## Disclaimer

Independent fan project, not affiliated with or endorsed by Blizzard Entertainment or any private-server operator.

World of Warcraft trademarks and game assets belong to their respective owners. The included Cinzel font is distributed under the SIL Open Font License; its license is supplied with the download.

