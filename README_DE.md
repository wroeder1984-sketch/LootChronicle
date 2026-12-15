# ⚔️ Loot Chronicle

**Deine Sammlung. Deine Charaktere. Deine Farming-Checkliste.**

![Version](https://img.shields.io/badge/Version-0.7.0_Beta-blue)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Kostenlose Windows-Anwendung zur manuellen Verwaltung von WoW-Mounts, Haustieren, Farmversuchen und Legendary-Drops über mehrere Charaktere.

**[0.7.0 Beta herunterladen](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.7.0-beta)** · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

[English](README.md) | Deutsch | [Español](README_ES.md)

## Neu in 0.7.0 Beta

- Offline-Anleitung mit acht Themen ergänzt: Einrichtung, Charaktere, Mount-Farmziele, Runs und Drops, Katalog-Dropchancen, Raid-Haustiere, Legendaries und Backups.
- Anleitung über **Anleitung**, **F1** oder den Button im Neuigkeitenfenster öffnen.
- Themenauswahl, Zurück/Weiter und Scrollbereiche für kleinere Fenster ergänzt.
- Anleitung vollständig auf Deutsch, Englisch und Spanisch. Sprachwechsel behält das Thema bei und verändert nicht die restliche Programmsprache.
- **14 manuell vorgegebene Mount-Dropchancen** ergänzt; als feste Prozentwerte pro Versuch in Mount-Liste und Vorschau sichtbar.
- Ohne gültige hinterlegte Dropchance bleibt dieser Bereich leer.
- Farming behält Versuchszähler pro Charakter und insgesamt, frühere Versuche und die getrennte Erfassung erhaltener Drops.
- Programm- und EXE-Versionsangaben auf **0.7.0 Beta** aktualisiert.

## Mount-Dropchancen

Der Katalog zeigt manuell vorgegebene, feste Prozentwerte pro Versuch. Werte können je Server abweichen; sie werden nicht aus Versuchszahlen berechnet. Enthalten bleiben 626 Mounts und 78 Raid-Haustiere.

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

## Farming und Legendary-Tracking

Klappe einen Charakter auf, sieh deine Ziele und hake erledigte Versuche ab. Den tatsächlichen Fund markierst du getrennt über „Erhalten“.

Wähle für jedes Legendary den Charakter, mit dem du es farmst. Zum Start enthalten: Thunderfury, Sulfuras, Kriegsgleven von Azzinoth und Thori’dal. Einzelne Fesseln und Waffen-Drops werden separat erfasst.

Das Tracking umfasst Drops und Komponenten, keine vollständigen Herstellungsmaterialien, Questreihen oder Transmog-Freischaltungen.

## Mount-Sammlung

Durchsuche den Katalog, markiere bereits erhaltene Mounts und wähle mit dem Stern deine gemeinsamen Farmziele aus. Wähle eine Erweiterung von Classic bis Legion und blende auf Wunsch spätere Inhalte aus.

## Screenshots — 0.5.0 Alpha (bisherige Oberfläche)

### Farmingübersicht

![Farmingübersicht](screenshots/farming-overview-0.5.png)

### Legendary-Tracking

![Legendary-Tracking](screenshots/legendaries-0.5.png)

### Mount-Katalog

![Mount-Katalog](screenshots/mount-catalog-0.5.png)

## Erste Schritte

1. **LootChronicle-0.7.0-beta-win-x64.zip** unter den Assets des Releases herunterladen.
2. Das vollständige Archiv entpacken.
3. Den enthaltenen Ordner **v0.7.0-beta** öffnen und **LootChronicle.exe** starten.
4. Sprache und Erweiterung auswählen.
5. Charaktere anlegen und Mount-Farmziele auswählen.
6. Legendary-Ziele dem gewünschten Charakter zuordnen.
7. Unter Farming erledigte Versuche eintragen.
8. **Anleitung** links oben oder **F1** öffnet die Einführung mit acht Themen.

Eine Installation ist nicht erforderlich. Die .NET-Laufzeit ist enthalten. Das vollständige Archiv entpacken, damit die Schriftlizenz erhalten bleibt.

Die Veröffentlichung ist eine Windows-x64-Anwendung auf Basis von .NET 10/WPF.

## Weitere Funktionen

- Automatisches Speichern.
- Manuelle und automatische Backups mit Wiederherstellung.
- Statistiken über Farmversuche.
- Einstellbare Reset-Zeiten.
- Themes und Schriftgrößeneinstellungen.
- Update-Prüfung.
- Oberfläche auf Deutsch, Englisch und Spanisch.
- Kernfunktionen offline nutzbar.

## Manuelle Erfassung und persönliche Daten

Loot Chronicle ist eine eigenständige Anwendung und kein Ingame-Addon. Das Programm liest weder Spielfortschritt noch Instanzsperren automatisch aus, automatisiert kein Gameplay und benötigt keine WoW-Zugangsdaten.

Sperrinformationen werden anhand deiner Einträge, der Katalogdaten und der eingestellten Reset-Zeiten berechnet. Die Kernfunktionen arbeiten offline; Update-Prüfung und externe Links benötigen eine Internetverbindung.

Vor einem Update bitte ein Backup erstellen. Deine Benutzerdaten liegen getrennt von der Programmdatei lokal unter:

`%LOCALAPPDATA%\LootChronicle`

## SHA-256 — 0.7.0 Beta

Diese Prüfsummen gehören zum bereitgestellten Paket **LootChronicle-0.7.0-beta-win-x64.zip** und seiner EXE.

**LootChronicle.exe:** `ba7788800e67b110d67b0370d2a6effb1c9f7cde2e2b201f5441a208e1e44069`

**LootChronicle-0.7.0-beta-win-x64.zip:** `37e819ee8bad9266e83115fe1287f82620e2a8fc8d094e60d5ef564b778d32e3`

Die EXE im ZIP wurde mit der fertigen EXE abgeglichen. Ein VirusTotal-Bericht für genau diesen Build ist noch nicht ergänzt. Ein Neubau verändert den Hash.

## Öffentliche Beta

Katalogfehler, Duplikate und falsche Farmingangaben sind weiterhin möglich. Bitte meldet falsche Einträge über das Programm oder die Community-Kanäle.

Der Erweiterungsfilter prüft nicht die Verfügbarkeit, Dropchancen oder Reset-Regeln jedes Privatservers.

## Geplante Updates — noch nicht in 0.7.0 enthalten

- Begleitende Apps für Android und iPhone.
- Optionale Synchronisierung zwischen PC und Handy über Azure.
- Weiterhin lokale PC-Nutzung ohne Cloud-Konto.
- Weitere Legendary-Ziele und Verbesserungen am Komponenten-Tracking.
- Weitere Verbesserungen an Oberfläche und Katalog.

Veröffentlichungstermine stehen noch nicht fest. Handy-Apps und Synchronisierung sind noch nicht enthalten. Spielzeuge gehören nicht zur aktuellen Roadmap.

## Feedback und Unterstützung

[Zum Discord](https://discord.gg/ZBUZF6MrjV), [Fehler melden](https://github.com/wroeder1984-sketch/LootChronicle/issues) oder per E-Mail an **lootchronicle@gmail.com**.

Loot Chronicle ist kostenlos. Spenden sind freiwillig und schalten keine zusätzlichen Funktionen frei.

[Ko-fi](https://ko-fi.com/lootchronicle) · [PayPal](https://paypal.me/lootchronicle)

## Hinweise

Unabhängiges Fanprojekt ohne Verbindung zu oder Unterstützung durch Blizzard Entertainment oder einen Privatserver-Betreiber.

World-of-Warcraft-Marken und Spielgrafiken gehören ihren jeweiligen Rechteinhabern. Die enthaltene Schrift Cinzel steht unter der SIL Open Font License; die Lizenz wird mitgeliefert.

