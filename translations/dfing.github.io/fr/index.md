---
title: "Traduction de Dwarf Fortress en Français"
description: "Traduction pour la version 50.* et plus récentes de Dwarf Fortress"
lang: "fr" # replace it with your language code
permalink: /fr/
layout: download_page
downloads:
    windows_description: "Version Windows:"
    linux_description: "Version Linux:"
---

Le programme d’installation de la traduction installe et met à jour les traductions de Dwarf Fortress. Il télécharge les fichiers de la langue choisie et ajoute ou remplace les fichiers nécessaires dans le dossier du jeu.

Le programme d’installation prend en charge Dwarf Fortress à partir de la version 50.10, y compris les versions 51, 52 et 53. Les éditions Steam, itch.io et Classic sont prises en charge sous Windows et Linux.

Quelques instructions sur l'installation des traductions:

- Téléchargez le programme d'installation, décompressez-le, exécutez le fichier `dfint-installer`.
- Sélectionnez («Ouvrir») le fichier exécutable du jeu (`Dwarf Fortress.exe` ou `dwarfort`). Vous pouvez également placer le fichier `dfint-installer` dans le répertoire du jeu, ce qui lui permettra de trouver automatiquement l'exécutable du jeu.
- Choisissez une langue, puis cliquez sur le bouton **Installer** (Install) ou **Mettre à jour** (Update).
- Exécuter le jeu.
- Pour actualiser la traduction ou sa configuration après une mise à jour du jeu, fermez le jeu, relancez le programme d’installation et appliquez de nouveau la traduction.

Si vous rencontrez des problèmes avec l'installateur (par exemple, si vous utilisez Windows 7 ou 8), vous pouvez utiliser le [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"} à la place.

![screenshot](screenshot.png){:.centered}

### Liens

- [Projet de traduction sur Transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) – vous pouvez y participer à la traduction du jeu dans votre langue.
- [Le projet sur github](https://github.com/dfint) - c'est l'endroit où nous développons les outils pour la localisation de la traduction
- [Le site officiel de Dwarf Fortress](https://bay12games.com/dwarves/), [steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
