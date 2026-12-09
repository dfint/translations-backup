---
title: "Traducción de Dwarf Fortress a español"
description: "Traducción de Dwarf Fortress para versiones 50.* y posteriores"
lang: "es" # replace it with your language code
permalink: /spanish/
layout: download_page
downloads:
    windows_description: "Versión de Windows:"
    linux_description: "Versión de Linux:"
---

El instalador de localización instala y actualiza traducciones de Dwarf Fortress. Descarga los archivos del idioma seleccionado y añade o sustituye los archivos necesarios en la carpeta del juego.

El instalador es compatible con Dwarf Fortress a partir de la versión 50.10, incluidas las versiones 51, 52 y 53.
Es compatible con las ediciones de Steam, itch.io y Classic para Windows y Linux.

Instrucciones breves para instalar la traducción:

- Descargue el paquete, descomprímalo, ejecute el archivo `dfint-installer`.
- Seleccione ("Abrir") el archivo ejecutable del juego (`Dwarf Fortress.exe` o `dwarfort`). También se puede colocar el archivo `dfint-installer` en la carpeta del juego, así no sera necesario especificar la ruta al archivo ejecutable cuando se ejecute por primera vez.
- Elija un idioma y pulse el botón **Instalar** (Install) o **Actualizar** (Update).
- Inicie el juego.
- Para actualizar la traducción o su configuración después de actualizar el juego, cierre el juego, vuelva a abrir el instalador y aplique de nuevo la localización.

Si tiene problemas con el instalador (p. ej. si utiliza Windows 7 u 8), puede utilizar el [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"} en su lugar.

![screenshot](screenshot.png){:.centered}

### Enlaces

- [Proyecto de traducción en transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) - aquí puedes participar en la traducción del juego a tu idioma.
- [Proyecto en github](https://github.com/dfint) - aquí se están desarrollando las herramientas de localización.
- [Sitio oficial de Dwarf Fortress](https://bay12games.com/dwarves/), [steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
