---
title: "Översättning av Dwarf Fortress till svenska"
description: "Lokalisering för Dwarf Fortress 50.* och senare versioner"
lang: "sv" # replace it with your language code
permalink: /sv/
layout: download_page
downloads:
    windows_description: "Windows-version:"
    linux_description: "Linux-version:"
---

Lokaliseringsinstallationsprogrammet installerar och uppdaterar översättningar för Dwarf Fortress. Det hämtar filerna för det valda språket och lägger till eller ersätter de filer som behövs i spelmappen.

Installationsprogrammet stöder Dwarf Fortress från version 50.10, inklusive versionerna 51, 52 och 53. Utgåvorna Steam, itch.io och Classic stöds för Windows och Linux.

Kortfattade instruktioner för hur du installerar översättningen:

- Hämta installationsprogrammet, packa upp det och kör filen `dfint-installer`.
- Välj spelets körbara fil (`Dwarf Fortress.exe` eller `dwarfort`) via ”Öppna”. Du kan också lägga filen `dfint-installer` i spelets katalog, så hittar installationsprogrammet spelets körbara fil automatiskt.
- Välj ett språk och klicka på knappen **Installera** eller **Uppdatera**.
- Starta spelet.
- Om du vill uppdatera översättningen eller dess inställningar efter en speluppdatering stänger du spelet, öppnar installationsprogrammet igen och tillämpar lokaliseringen på nytt.

Om du får problem med installationsprogrammet, till exempel om du använder Windows 7 eller 8, kan du använda [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"} i stället.

![screenshot](screenshot.png){:.centered}

### Länkar

- [Översättningsprojektet på Transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) – här kan du bidra till att översätta spelet till ditt språk.
- [Projektet på GitHub](https://github.com/dfint) – här utvecklar vi verktyg för lokalisering.
- [Dwarf Fortress officiella webbplats](https://bay12games.com/dwarves/), [Steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
