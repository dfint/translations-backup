---
title: "Переклад Dwarf Fortress українською мовою"
description: "Українізатор для 50.* і новіших версій Dwarf Fortress"
lang: "uk" # replace it with your language code
permalink: /uk/
layout: download_page
downloads:
    windows_description: "Версія для Windows:"
    linux_description: "Версія для Linux:"
---

Інсталятор локалізації встановлює й оновлює переклади Dwarf Fortress. Він завантажує файли для вибраної мови й додає або замінює потрібні файли в папці гри.

Інсталятор підтримує Dwarf Fortress версії 50.10 і новіші, зокрема версії 51, 52 і 53. Підтримуються видання Steam, itch.io та Classic для Windows і Linux.

Коротка інструкція зі встановлення перекладу:

- Завантажте пакет, розпакуйте його й запустіть файл `dfint-installer`.
- Виберіть виконуваний файл гри (`Dwarf Fortress.exe` або `dwarfort`). Можна також помістити `dfint-installer` у папку гри, щоб інсталятор автоматично знайшов виконуваний файл.
- Виберіть мову й натисніть **Установити** (Install) або **Оновити** (Update).
- Запустіть гру.
- Щоб поновити переклад або його налаштування після оновлення гри, закрийте гру, знову запустіть інсталятор і застосуйте локалізацію ще раз.

Якщо у вас виникли проблеми з інсталятором (наприклад, ви користуєтеся Windows 7 або 8), замість цього можна скористатися [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"}.

![screenshot](screenshot.png){:.centered}

### Посилання

- [Проєкт перекладу на Transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) – тут ви можете долучитися до перекладу Dwarf Fortress українською мовою.
- [Проєкт на GitHub](https://github.com/dfint) – тут ми розробляємо інструменти для локалізації.
- [Офіційний сайт Dwarf Fortress](https://bay12games.com/dwarves/), [steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
