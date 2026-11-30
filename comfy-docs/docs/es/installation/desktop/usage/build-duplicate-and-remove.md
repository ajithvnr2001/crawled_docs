---
url: https://docs.comfy.org/es/installation/desktop/usage/build-duplicate-and-remove/
title: Duplicar o eliminar un build en Comfy Desktop - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:35.261182+00:00
---

# Duplicar o eliminar un build en Comfy Desktop - ComfyUI

> Source: https://docs.comfy.org/es/installation/desktop/usage/build-duplicate-and-remove/

## En esta página

Volver arriba

  * Duplicar una compilación
  * Eliminar una compilación



Builds

# Duplicar o eliminar un build en Comfy Desktop

Copiar páginaCopiar página

Copia un build de Comfy Desktop para cambiarlo sin tocar el original, olvida un build y conserva sus archivos, o desinstálalo y bórralos.

Copiar páginaCopiar página

Esta página cubre cómo duplicar un build, olvidarlo y desinstalarlo. Para instalar, agregar o conectar el build, consulta [Builds](https://docs.comfy.org/es/installation/desktop/usage/instance-management). **More** en la página del build reúne las tres acciones de esta página. ![Menú More en la página del build, numerado: 1 Duplicate, 2 Forget, 3 Uninstall](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-more-menu.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=ff62f6d2badb60a443d291e199d4a816)

  1. **Duplicate** : copia el build con otro nombre.
  2. **Forget** : quita el build de Comfy Desktop y conserva su carpeta.
  3. **Uninstall** : quita el build y borra sus archivos.



## Duplicar una compilación

Una copia duplicada es una copia de una compilación que puedes modificar sin tocar la original. Puedes duplicar una compilación **Standalone** o un Developer Platform Build desde el espacio de trabajo de tu equipo.

  1. En el [menú de acciones rápidas](https://docs.comfy.org/es/installation/desktop/usage/instance-management#acciones-r%C3%A1pidas-desde-la-lista-de-compilaciones) o en el menú **More** , selecciona **Duplicar**.
  2. En **Duplicar compilación** , escribe un nombre para la copia.
  3. Haz clic en **Duplicar**.

Comfy Desktop crea la copia junto a la original. Cuando la copia está lista, Comfy Desktop abre la página de la compilación de la copia. Para copiar una compilación y modificarla en un solo paso, usa **Copiar y actualizar** en [Actualizar ComfyUI](https://docs.comfy.org/es/installation/desktop/usage/build-management#actualizar-comfyui) o **Copiar y cambiar PyTorch** en [Cambiar PyTorch](https://docs.comfy.org/es/installation/desktop/usage/build-management#cambiar-pytorch).

## Eliminar una compilación

Dos acciones eliminan una compilación. **Forget** conserva sus archivos en el disco. **Uninstall** los borra. **Forget** elimina la compilación de Comfy Desktop. Su carpeta permanece en tu equipo y puedes volver a agregarla con [**Add existing build**](https://docs.comfy.org/es/installation/desktop/usage/instance-management#agregar-un-comfyui-que-ya-tienes).

  1. Abre la [página de la compilación](https://docs.comfy.org/es/installation/desktop/usage/instance-management#administrar-builds) y luego haz clic en **More**.
  2. Selecciona **Forget** y luego confirma en **Forget build**.

En una compilación remota, **Forget** elimina la conexión. El servidor no cambia. Una compilación **Standalone** que Comfy Desktop creó a partir de Legacy Desktop no tiene **Forget**. **Uninstall** elimina una compilación de este equipo. En una compilación remota, la elimina de Comfy Desktop y no modifica el servidor.

**Uninstall** borra de forma permanente la compilación y todos sus archivos, y no puedes deshacerlo. Las demás compilaciones no se ven afectadas. Si cancelas una desinstalación, no puedes restaurar los archivos que Comfy Desktop ya eliminó.

  1. Detén la compilación si se está ejecutando.
  2. En el [menú de acciones rápidas](https://docs.comfy.org/es/installation/desktop/usage/instance-management#acciones-r%C3%A1pidas-desde-la-lista-de-compilaciones) o en el menú **More** , selecciona **Uninstall**.
  3. Verifica la carpeta que muestra el diálogo y luego haz clic en **Uninstall**.

La compilación muestra **Uninstalling** y el porcentaje. Cuando finaliza, la compilación desaparece de la **barra lateral** y de la página **Builds**. Para detener la desinstalación:

  1. En el menú de acciones rápidas, selecciona **Cancel**.
  2. Haz clic en **Stop uninstalling**.

La compilación permanece en tu lista de compilaciones. No puedes restaurar los archivos que Comfy Desktop ya eliminó, así que desinstala la compilación de nuevo para finalizar. Si la desinstalación falla, consulta [Corregir una compilación que falla](https://docs.comfy.org/es/installation/desktop/usage/build-troubleshooting#corregir-un-build-que-falla).

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/installation/desktop/usage/build-duplicate-and-remove.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/installation/desktop/usage/build-duplicate-and-remove)

[Terminal](https://docs.comfy.org/es/installation/desktop/usage/build-terminal)[Corregir un build](https://docs.comfy.org/es/installation/desktop/usage/build-troubleshooting)
