# ⚔️ Loot Chronicle

**Your collection. Your characters. Your farming checklist.**

![Version](https://img.shields.io/badge/Version-0.6.0_Beta-blue)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Free Windows application for manually tracking WoW mount and pet collections, farming attempts and legendary drops across multiple characters.

**[Download 0.6.0 Beta](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.6.0-beta)** · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

English | [Deutsch](README_DE.md) | [Español](README_ES.md)

## New in 0.6.0 Beta

- First public beta: pet collection and farming tracking join mounts and legendary drops.
- Added 88 farmable raid and dungeon pets available by Legion: 78 raid pets and 10 dungeon pets.
- Expand or collapse the pet catalog by instance expansion, then by raid or dungeon.
- Track owned copies from 0/3 to 3/3 with plus/minus controls and select farming targets with the star.
- Search pets and filter by collection progress or farming targets; the selected expansion limit still applies.
- Embedded all 88 pet icons, including the missing Siege of Orgrimmar, Warlords of Draenor and Legion images.
- Updated application and file versions to 0.6.0 Beta.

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

1. Download **v0.6.0-beta.zip** from the release Assets.
2. Extract the complete archive.
3. Open the included **v0.6.0-beta** folder and launch **LootChronicle.exe**.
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

## VirusTotal and SHA-256 — 0.6.0 Beta

The final executable and the executable inside the ZIP were checked and match the file hash in this report.

[VirusTotal report](https://www.virustotal.com/gui/file/d44cb36548247f875a70145abf8e6c339be479231dde22eb9a706f6436fd6c6f/detection)

**LootChronicle.exe SHA-256:** `d44cb36548247f875a70145abf8e6c339be479231dde22eb9a706f6436fd6c6f`

**v0.6.0-beta.zip SHA-256:** `54abb2fcba0ef8e6a2a6b3e48aa300285787875fe96d2559e3299fa6cdccf313`

Check that the executable inside the ZIP matches the report's file hash. A scan is not a guarantee of safety; each new build requires a new check.

## Public beta

Catalog errors, duplicate entries and incorrect farming information may remain. Please report incorrect entries through the application or community channels.

The expansion filter does not verify availability, drop rates or reset rules for every private server.

## Planned updates — not included in 0.6.0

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

