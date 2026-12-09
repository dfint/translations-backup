---
title: "Dwarf Fortress-тің сіздің тіліңізге аудармасы"
description: "Dwarf Fortress-тің 50.* және одан да жаңа нұсқаларына локализация"
lang: "kk" # replace it with your language code
permalink: /kk/
layout: download_page
downloads:
    windows_description: "Windows нұсқасы:"
    linux_description: "Linux нұсқасы:"
---

The localization installer installs and updates translations for Dwarf Fortress. It downloads the files for the selected language and adds or replaces the necessary files in your game folder.

The installer supports Dwarf Fortress 50.10 and later, including versions 51, 52, and 53.
Steam, itch.io, classic versions for both Windows and Linux platforms are supported.

Brief instructions on how to install the translation:

- Download the installer, unpack it, execute the `dfint-installer` file.
- Select ("Open") the game's executable file (`Dwarf Fortress.exe` or `dwarfort`). Alternatively, you can put the `dfint-installer` file into the game's directory, then it will find the game's executable by itself.
- Choose a language, then click the button labeled **Install** or **Update**.
- Run the game.
- To refresh the translation or its configuration after a game update, close the game, reopen the installer, and apply the localization again.

If you have some troubles with the installer (e.g. you are useing Windows 7 or 8), you can use the [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"} instead.

![screenshot](screenshot.png){:.centered}

### Links

- [Translation project on transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) - here you can participate in translation of the game to your language
- [The project on github](https://github.com/dfint) - this is a place where we develop tools for the localization
- [The official Dwarf Fortress site](https://bay12games.com/dwarves/), [steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
