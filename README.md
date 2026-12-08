# ⚔️ Loot Chronicle

**Your collection. Your characters. Your farming checklist.**

![Version](https://img.shields.io/badge/Version-0.5.0_Alpha-orange)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Free Windows application for manually tracking WoW mount collections, farming attempts and legendary drops across multiple characters.

**[Download 0.5.0 Alpha](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.5.0-alpha)** · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

English | [Deutsch](README_DE.md) | [Español](README_ES.md)

## New in 0.5.0 Alpha

- Redesigned farming overview with expandable character sections.
- Shared mount farming targets across your characters automatically.
- Checkboxes for daily/weekly attempts and “+1” for unlimited attempts.
- Undo accidentally recorded attempts.
- Dedicated Legendaries tab with character assignments.
- Obtained legendary drops/components saved per character.
- Guided setup and a multilingual introduction with language buttons.
- Simplified mount catalog and catalog editor.
- Extended backups and a new application icon.

## Farming and legendary tracking

Expand a character to see your targets and check off completed attempts. Mark an item as obtained separately when it actually drops.

Choose the character farming each legendary. Initial targets are Thunderfury, Sulfuras, the Warglaives of Azzinoth and Thori’dal. Individual bindings and weapon drops are tracked separately.

This is drop/component tracking, not a complete crafting-material, quest or transmog-unlock tracker.

## Mount collection

Browse the catalog, mark mounts you own and use the star to select shared farming targets. Choose an expansion from Classic through Legion and optionally hide later content.

## Screenshots — 0.5.0 Alpha

### Farming overview

![Farming overview](screenshots/farming-overview-0.5.png)

### Legendary tracking

![Legendary tracking](screenshots/legendaries-0.5.png)

### Mount catalog

![Mount catalog](screenshots/mount-catalog-0.5.png)

## Getting started

1. Download **v0.5.0-alpha.zip** from the release Assets.
2. Extract the complete archive.
3. Open the included **v0.5.0-alpha** folder and launch **LootChronicle.exe**.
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

## VirusTotal and verified checksums — 0.5.0 Alpha

[View the VirusTotal report](https://www.virustotal.com/gui/file/9b8a9aee78b780a4875b1cfe38c5acfc29ab5dd7f13bfba3734f462095f1bc41/detection)

**LootChronicle.exe SHA-256:**

`9b8a9aee78b780a4875b1cfe38c5acfc29ab5dd7f13bfba3734f462095f1bc41`

**v0.5.0-alpha.zip SHA-256:**

`85b02b44715082c575422f8cb96e3da615af6c6235ae16a758efe24e21ec0304`

The EXE inside the release ZIP was checked and matches the file identifier in this report. Consult the report for current detection results; a scan is not a guarantee of safety. Each new build requires a new check.

## Public alpha

Catalog errors, duplicate entries and incorrect farming information may remain. Please report incorrect entries through the application or community channels.

The expansion filter does not verify availability, drop rates or reset rules for every private server.

## Planned updates — not included in 0.5.0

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
