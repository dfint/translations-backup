---
title: "Tłumaczenie Dwarf Fortress na język polski"
description: "Lokalizacja Dwarf Fortress dla wersji 50.* i nowszych"
lang: "pl" # replace it with your language code
permalink: /pl/
layout: download_page
downloads:
    windows_description: "Wersja dla systemu Windows:"
    linux_description: "Wersja dla systemu Linux:"
---

Instalator lokalizacji instaluje i aktualizuje tłumaczenia Dwarf Fortress. Pobiera pliki dla wybranego języka, a następnie dodaje lub zastępuje potrzebne pliki w folderze gry.

Instalator obsługuje Dwarf Fortress od wersji 50.10, w tym wersje 51, 52 i 53. Obsługiwane są wydania Steam, itch.io i Classic dla systemów Windows i Linux.

Krótka instrukcja instalacji tłumaczenia:

- Pobierz pakiet, rozpakuj go i uruchom plik `dfint-installer`.
- Wybierz plik wykonywalny gry (`Dwarf Fortress.exe` lub `dwarfort`). Możesz też umieścić plik `dfint-installer` w katalogu gry, a instalator automatycznie znajdzie plik wykonywalny.
- Wybierz język, a następnie kliknij **Zainstaluj** (Install) lub **Aktualizuj** (Update).
- Uruchom grę.
- Aby odświeżyć tłumaczenie lub jego konfigurację po aktualizacji gry, zamknij grę, ponownie uruchom instalator i zastosuj lokalizację jeszcze raz.

Jeżeli masz problemy z instalatorem (np. używasz Windows 7 lub 8), możesz skorzystać z narzędzia [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"}.

![screenshot](screenshot.png){:.centered}

### Linki

- [Projekt tłumaczenia na Transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) – tutaj możesz wziąć udział w tłumaczeniu gry na swój język.
- [Projekt na GitHubie](https://github.com/dfint) – tutaj tworzymy narzędzia do lokalizacji.
- [Oficjalna strona Dwarf Fortress](https://bay12games.com/dwarves/), [steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
