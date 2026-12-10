# ⚔️ Loot Chronicle

**Your collection. Your characters. Your farming checklist.**

![Version](https://img.shields.io/badge/Version-0.5.1_Alpha-orange)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Free Windows application for manually tracking WoW mount collections, farming attempts and legendary drops across multiple characters.

**[Download 0.5.1 Alpha](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.5.1-alpha)** · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

English | [Deutsch](README_DE.md) | [Español](README_ES.md)

## New in 0.5.1 Alpha

- Enter and correct previous farming attempts per character and target.
- Previous attempts are included in totals and cumulative probability statistics, without creating current lockouts or counting as today's runs.
- Added 23 mounts and updated 39 existing entries to cover 60 Tauri Shop offers as 62 individual mounts. The catalog now contains 626 entries.
- Added 62 mount images and checked German, English and Spanish names. Tauri Shop availability is marked as server-specific.
- Added missing boss and instance information for Armored Razzashi Raptor, Drake of the North Wind, Drake of the South Wind, Experiment 12-B, Blue Drake and Astral Cloud Serpent.
- Vitreous Stone Drake remains repeatable for normal-difficulty runs.
- Custom image paths work for mounts without a mount-journal ID.
- Set the main-window/taskbar icon; aligned catalog-editor Release settings with the self-contained main application.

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

1. Download **v0.5.1-alpha.zip** from the release Assets.
2. Extract the complete archive.
3. Open the included **v0.5.1-alpha** folder and launch **LootChronicle.exe**.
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

## VirusTotal and SHA-256 — 0.5.1 Alpha

The final executable and the executable inside the ZIP were checked and match the file hash in this report.

[VirusTotal report](https://www.virustotal.com/gui/file/3212ba83d1e1686d3af98a1a620988ac9c5ae7b0ade1222bfa34c4ef52fcf940/detection)

**LootChronicle.exe SHA-256:** `3212ba83d1e1686d3af98a1a620988ac9c5ae7b0ade1222bfa34c4ef52fcf940`

**v0.5.1-alpha.zip SHA-256:** `050128df9fc4d68fca23edd399434f22c25adf20d1589bb28e96d8eba3458bd0`

Check that the executable inside the ZIP matches the report's file hash. A scan is not a guarantee of safety; each new build requires a new check.

## Public alpha

Catalog errors, duplicate entries and incorrect farming information may remain. Please report incorrect entries through the application or community channels.

The expansion filter does not verify availability, drop rates or reset rules for every private server.

## Planned updates — not included in 0.5.1

- Android and iPhone companion apps.
- Optional PC/mobile synchronization through Azure.
- Continued local PC use without a cloud account.
- More legendary targets and improvements to component tracking.
- Pets obtainable from raids and dungeons.
- Further interface improvements and catalog corrections.

No release dates have been announced. Pets, mobile apps and synchronization are not included yet. Toys are not part of the current roadmap.

## Feedback and support

[Join Discord](https://discord.gg/ZBUZF6MrjV), [report an issue](https://github.com/wroeder1984-sketch/LootChronicle/issues) or email **lootchronicle@gmail.com**.

Loot Chronicle is free. Donations are optional and do not unlock additional features.

[Ko-fi](https://ko-fi.com/lootchronicle) · [PayPal](https://paypal.me/lootchronicle)

## Disclaimer

Independent fan project, not affiliated with or endorsed by Blizzard Entertainment or any private-server operator.

World of Warcraft trademarks and game assets belong to their respective owners. The included Cinzel font is distributed under the SIL Open Font License; its license is supplied with the download.

