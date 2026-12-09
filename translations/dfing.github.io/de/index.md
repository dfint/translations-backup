---
title: "Dwarf Fortress auf Deutsch"
description: "Lokalisierung für Dwarf Fortress ab Version 50.* und alle neueren Versionen"
lang: "de" # replace it with your language code
permalink: /de/
layout: download_page
downloads:
    windows_description: "Windows-Version:"
    linux_description: "Linux-Version:"
---

Das Lokalisierungsprogramm installiert und aktualisiert Übersetzungen für Dwarf Fortress. Es lädt die Dateien für die ausgewählte Sprache herunter und fügt die benötigten Dateien im Spielordner hinzu oder ersetzt sie.

Das Installationsprogramm unterstützt Dwarf Fortress ab Version 50.10, einschließlich der Versionen 51, 52 und 53. Die Steam-, itch.io- und Classic-Ausgaben werden unter Windows und Linux unterstützt.

Kurzanleitung zur Installation der Übersetzung:

- Laden Sie den Installer herunter, entpacken Sie ihn und führen Sie die Datei `dfint-installer` aus.
- Wählen Sie die ausführbare Datei des Spiels aus (`Dwarf Fortress.exe` oder `dwarfort`). Alternativ können Sie die Datei `dfint-installer` in das Verzeichnis des Spiels legen. Anschließend findet sie die ausführbare Datei des Spiels von selbst.
- Wählen Sie eine Sprache und klicken Sie auf **Installieren** (Install) oder **Aktualisieren** (Update).
- Führen Sie das Spiel aus.
- Um die Übersetzung oder ihre Konfiguration nach einem Spielupdate zu aktualisieren, beenden Sie das Spiel, starten Sie das Installationsprogramm erneut und wenden Sie die Lokalisierung erneut an.

Wenn Sie Probleme mit dem Installationsprogramm haben (z. B. wenn Sie Windows 7 oder 8 verwenden), können Sie stattdessen den [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"} verwenden.

![screenshot](screenshot.png){:.centered}

### Links

- [Übersetzungsprojekt auf Transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) - hier können Sie an der Übersetzung des Spiels in Ihre Sprache teilnehmen.
- [Das Projekt auf GitHub](https://github.com/dfint) - hier entwickeln wir Tools für die Lokalisierung
- [Die offizielle Dwarf Fortress-Site](https://bay12games.com/dwarves/), [steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
