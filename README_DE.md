# ⚔️ Loot Chronicle

**Deine Sammlung. Deine Charaktere. Deine Farming-Checkliste.**

![Version](https://img.shields.io/badge/Version-0.5.1_Alpha-orange)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Kostenlose Windows-Anwendung zur manuellen Verwaltung von WoW-Mounts, Farmversuchen und Legendary-Drops über mehrere Charaktere.

**[0.5.1 Alpha herunterladen](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.5.1-alpha)** · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

[English](README.md) | Deutsch | [Español](README_ES.md)

## Neu in 0.5.1 Alpha

- Frühere Farmversuche je Charakter und Ziel nachtragen und korrigieren.
- Frühere Versuche fließen in Gesamtzahlen und kumulierte Wahrscheinlichkeiten ein. Sie erzeugen keine aktuellen Sperren und zählen nicht als heutige Runs.
- 23 neue Mounts und 39 vorhandene Einträge ergänzt: 60 Tauri-Shop-Angebote werden durch 62 einzelne Mounts abgedeckt. Der Katalog enthält jetzt 626 Einträge.
- 62 Mount-Bilder ergänzt sowie deutsche, englische und spanische Namen geprüft. Tauri-Shop-Verfügbarkeit ist als serverspezifisch gekennzeichnet.
- Fehlende Boss- und Instanzangaben für Gepanzerten Razzashiraptor, Drachen des Nordwinds, Drachen des Südwinds, Experiment 12-B, Blaudrachen und Astrale Wolkenschlange ergänzt.
- Der Vitriolsteindrache bleibt auf normaler Schwierigkeit mehrfach farmbar.
- Eigene Bildpfade funktionieren auch für Mounts ohne Mount-Journal-ID.
- Symbol für Hauptfenster und Taskleiste gesetzt; Release-Einstellungen des Katalogeditors an die eigenständige Hauptanwendung angeglichen.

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

1. **v0.5.1-alpha.zip** unter den Assets des Releases herunterladen.
2. Das vollständige Archiv entpacken.
3. Den enthaltenen Ordner **v0.5.1-alpha** öffnen und **LootChronicle.exe** starten.
4. Sprache und Erweiterung auswählen.
5. Charaktere anlegen und Mount-Farmziele auswählen.
6. Legendary-Ziele dem gewünschten Charakter zuordnen.
7. Unter Farming erledigte Versuche eintragen.

Eine Installation ist nicht erforderlich. Die .NET-Laufzeit ist enthalten. Das vollständige Archiv entpacken, damit die Schriftlizenz erhalten bleibt.

Die Veröffentlichung ist eine Windows-x64-Anwendung auf Basis von .NET 10/WPF.

## Weitere Funktionen

- Automatisches Speichern.
- Manuelle und automatische Backups mit Wiederherstellung.
- Farmingstatistiken und Wahrscheinlichkeitsberechnungen.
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

## VirusTotal und SHA-256 — 0.5.1 Alpha

Die fertige EXE und die EXE im ZIP wurden geprüft. Beide Hashwerte stimmen mit der Dateikennung des Berichts überein.

[VirusTotal-Bericht](https://www.virustotal.com/gui/file/3212ba83d1e1686d3af98a1a620988ac9c5ae7b0ade1222bfa34c4ef52fcf940/detection)

**LootChronicle.exe SHA-256:** `3212ba83d1e1686d3af98a1a620988ac9c5ae7b0ade1222bfa34c4ef52fcf940`

**v0.5.1-alpha.zip SHA-256:** `050128df9fc4d68fca23edd399434f22c25adf20d1589bb28e96d8eba3458bd0`

Der Hash der EXE im ZIP muss mit der Dateikennung des Berichts übereinstimmen. Ein Scan garantiert keine Sicherheit; jeder neue Build benötigt eine neue Prüfung.

## Öffentliche Alpha

Katalogfehler, Duplikate und falsche Farmingangaben sind weiterhin möglich. Bitte meldet falsche Einträge über das Programm oder die Community-Kanäle.

Der Erweiterungsfilter prüft nicht die Verfügbarkeit, Dropchancen oder Reset-Regeln jedes Privatservers.

## Geplante Updates — noch nicht in 0.5.1 enthalten

- Begleitende Apps für Android und iPhone.
- Optionale Synchronisierung zwischen PC und Handy über Azure.
- Weiterhin lokale PC-Nutzung ohne Cloud-Konto.
- Weitere Legendary-Ziele und Verbesserungen am Komponenten-Tracking.
- Farmbare Pets aus Raids und Dungeons.
- Weitere Verbesserungen an Oberfläche und Katalog.

Veröffentlichungstermine stehen noch nicht fest. Pets, Handy-Apps und Synchronisierung sind noch nicht enthalten. Spielzeuge gehören nicht zur aktuellen Roadmap.

## Feedback und Unterstützung

[Zum Discord](https://discord.gg/ZBUZF6MrjV), [Fehler melden](https://github.com/wroeder1984-sketch/LootChronicle/issues) oder per E-Mail an **lootchronicle@gmail.com**.

Loot Chronicle ist kostenlos. Spenden sind freiwillig und schalten keine zusätzlichen Funktionen frei.

[Ko-fi](https://ko-fi.com/lootchronicle) · [PayPal](https://paypal.me/lootchronicle)

## Hinweise

Unabhängiges Fanprojekt ohne Verbindung zu oder Unterstützung durch Blizzard Entertainment oder einen Privatserver-Betreiber.

World-of-Warcraft-Marken und Spielgrafiken gehören ihren jeweiligen Rechteinhabern. Die enthaltene Schrift Cinzel steht unter der SIL Open Font License; die Lizenz wird mitgeliefert.

