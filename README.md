# ⚔️ Loot Chronicle

**Your collection. Your characters. Your farming checklist.**

![Version](https://img.shields.io/badge/Version-0.6.1_Beta-blue)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Free Windows application for manually tracking WoW mount and pet collections, farming attempts and legendary drops across multiple characters.

**[Download 0.6.1 Beta](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.6.1-beta)** · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

English | [Deutsch](README_DE.md) | [Español](README_ES.md)

## New in 0.6.1 Beta

- Restricted the pet catalog to **78 raid pets**.
- Removed all **10 dungeon and dungeon-event pets**, including Deadmines, Scarlet Monastery and the dungeon version of Zul'Aman.
- Retained the existing data and images for all remaining raid pets.
- Expansion and raid groups remain expandable; collection tracking from 0/3 to 3/3, search and farming targets remain available.
- Updated the application version label to **0.6.1 Beta**.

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

1. Download **v0.6.1-beta.zip** from the release Assets.
2. Extract the complete archive.
3. Open the included **v0.6.1-beta** folder and launch **LootChronicle.exe**.
4. Choose your language and expansion.
5. Add your characters and select mount farming targets.
6. Assign legendary targets to the character farming them.
7. Open Farming and start recording completed attempts.

No installation is required. The .NET runtime is included. Extract the complete archive to retain the font license.

The release is a Windows x64 application built with .NET 10/WPF.

## Other features

- Automatic saving.
- Manual and automatic backups with restoration.
- Farming statistics and probability calculations.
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

## VirusTotal and SHA-256 — 0.6.1 Beta

[VirusTotal report](https://www.virustotal.com/gui/file/743318a264af67b3bf483fa2f95fc8018337398b0881a1b8036c2e939b635811/detection) — **0/66 detections** when checked on December 14, 2026.

**SHA-256 of the EXE covered by this report:** `743318a264af67b3bf483fa2f95fc8018337398b0881a1b8036c2e939b635811`

Compare the executable's hash with the report. It applies only to that exact file; a new build needs a new check. The release asset's ZIP checksum is shown by GitHub once the file is uploaded.

## Public beta

Catalog errors, duplicate entries and incorrect farming information may remain. Please report incorrect entries through the application or community channels.

The expansion filter does not verify availability, drop rates or reset rules for every private server.

## Planned updates — not included in 0.6.1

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

