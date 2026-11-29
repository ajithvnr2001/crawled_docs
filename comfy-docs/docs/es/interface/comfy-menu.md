---
url: https://docs.comfy.org/es/interface/comfy-menu/
title: Men\u00fa de ComfyUI: entradas de Archivo, Edici\u00f3n, Vista y Ayuda - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-29T16:04:39.237824+00:00
---

# Menú de ComfyUI: entradas de Archivo, Edición, Vista y Ayuda - ComfyUI

> Source: https://docs.comfy.org/es/interface/comfy-menu/

## En esta página

Volver arriba

  * Entradas
    * Archivo
    * Editar
    * Ver
    * Ayuda
  * Liberar memoria sin reiniciar
  * Dónde difiere el menú
  * Páginas relacionadas



Barra lateral izquierda

# Menú de ComfyUI: entradas de Archivo, Edición, Vista y Ayuda

Copiar páginaCopiar página

Referencia del menú Comfy de la barra lateral: cada entrada de Archivo, Edición, Vista y Ayuda, y los comandos que liberan memoria de GPU sin reiniciar.

Copiar páginaCopiar página

El menú Comfy se abre desde el logo de Comfy en la parte superior de la barra lateral izquierda. Contiene los comandos que no tienen un control en el lienzo: iniciar y guardar flujos de trabajo, ediciones del portapapeles, alternar vistas, liberar memoria de la GPU y enlaces de ayuda. ![El menú Comfy abierto desde el logo de Comfy en la parte superior de la barra lateral izquierda](https://mintcdn.com/dripart/zrLpE-zDJsjB7izy/images/interface/comfy-menu/comfy_menu.png?fit=max&auto=format&n=zrLpE-zDJsjB7izy&q=85&s=1ad1d09b4731a6dadfa9556bf6734315) Haz clic en el logo o en el chevron que está junto a él para abrir el menú. Una entrada que tiene un chevron a su derecha tiene un submenú: pasa el cursor sobre ella para abrirlo.

## Entradas

Entrada| Qué hace  
---|---  
**Nuevo**|  Inicia un flujo de trabajo en blanco  
**Archivo**|  Abre, guarda y exporta el flujo de trabajo  
**Editar**|  Deshacer y rehacer, portapapeles, Espacio de clip, definiciones de nodos, memoria de GPU  
**Ver**|  Panel inferior, modo de enfoque, minimapa, enlaces de nodos, zoom  
**Tema**|  Submenú de temas integrados y personalizados, con el activo marcado  
**Nodes 2.0**|  Interruptor para el renderizador Nodes 2.0, consulta [Nodes 2.0](https://docs.comfy.org/es/interface/nodes-2)  
**Explorar plantillas**|  Abre el explorador de plantillas, consulta [Plantillas](https://docs.comfy.org/es/interface/features/template)  
**Configuraciones**|  Abre el diálogo de configuraciones, igual que `Ctrl + ,`  
**Gestionar extensiones**|  Abre el administrador de nodos personalizados y extensiones del frontend  
**Ayuda**|  Seguimiento de problemas, documentación, Discord, foro, Acerca de y soporte  
  
### Archivo

Entrada| Atajo| Qué hace  
---|---|---  
**Abrir**| `Ctrl + O`| Abre un flujo de trabajo desde el disco  
**Guardar**| `Ctrl + S`| Guarda el flujo de trabajo actual  
**Guardar como**| |  Guarda con un nombre nuevo  
**Exportar**| |  Descarga el flujo de trabajo como JSON  
**Exportar (API)**| |  Descarga el prompt en formato API, consulta [Formato API de flujo de trabajo](https://docs.comfy.org/es/development/api-development/workflow-api-format)  
**Exportar (imagen del flujo de trabajo)**| |  Descarga un PNG del lienzo con el flujo de trabajo incrustado. Requiere el frontend 1.61.4 o posterior, consulta [Flujos de trabajo](https://docs.comfy.org/es/basic-concepts/workflow)  
  
### Editar

Entrada| Atajo| Qué hace  
---|---|---  
**Deshacer** / **Rehacer**| |  Recorre los cambios del lienzo  
**Copiar** / **Pegar**| |  Duplica los nodos seleccionados  
**Seleccionar todo**| `Ctrl + A`| Selecciona todos los nodos del lienzo  
**Borrar flujo de trabajo**| |  Vacía el lienzo. Los flujos de trabajo guardados no se eliminan  
**Espacio de clip**| |  Abre el espacio del portapapeles para imágenes y nodos copiados  
**Actualizar definiciones de nodos**| `R`| Recarga las definiciones de nodos sin reiniciar ComfyUI  
**Descargar modelos**| |  Libera la memoria de GPU ocupada por los modelos cargados  
**Descargar modelos y caché de ejecución**| |  También descarta los resultados en caché, por lo que la siguiente ejecución los vuelve a calcular  
  
![El submenú Editar con las dos entradas para descargar modelos](https://mintcdn.com/dripart/zrLpE-zDJsjB7izy/images/interface/comfy-menu/comfy_menu_edit.png?fit=max&auto=format&n=zrLpE-zDJsjB7izy&q=85&s=7440f5b48363dc5f9e77512d2a7c49d9)

### Ver

Entrada| Atajo| Qué hace  
---|---|---  
**Panel inferior**| |  Muestra u oculta el [panel inferior](https://docs.comfy.org/es/interface/bottom-panel)  
**Explorar plantillas**| |  Abre el explorador de plantillas  
**Modo de Enfoque**| |  Oculta todo excepto el lienzo, consulta [Controles del lienzo](https://docs.comfy.org/es/interface/canvas-controls)  
**Rendimiento del Lienzo**| |  Muestra u oculta el indicador de rendimiento del lienzo  
**Minimapa**| `Alt + Shift + M`| Muestra u oculta el minimapa  
**Enlaces de nodos**| |  Muestra u oculta la representación de los enlaces  
**Acercar** / **Alejar**| `Alt + =` / `Alt + -`| Acerca y aleja el lienzo  
**Ajustar al tamaño**| `.`| Ajusta los nodos seleccionados o, si no hay selección, todo el flujo de trabajo  
  
### Ayuda

Entrada| Abre  
---|---  
**Problemas de ComfyUI**|  El seguimiento de problemas de ComfyUI en GitHub  
**Documentos de ComfyUI**|  docs.comfy.org  
**Discord de Comfy-Org**|  El servidor de Discord de la comunidad  
**Foro de ComfyUI**|  El foro de ComfyUI  
**Acerca de ComfyUI**|  Información de versión y sistema, consulta [Acerca de](https://docs.comfy.org/es/interface/settings/about)  
**Contactar soporte**|  El formulario de soporte  
  
## Liberar memoria sin reiniciar

Dos entradas del menú Editar liberan memoria durante una sesión:

  * **Descargar modelos** quita de la memoria de la GPU todos los checkpoint, LoRA y VAE cargados.
  * **Descargar modelos y caché de ejecución** también borra los resultados de ejecución en caché, por lo que la siguiente ejecución los vuelve a calcular en lugar de reutilizarlos.

Usa la primera cuando quieras cargar un modelo diferente, y la segunda después de cambiar un archivo de modelo en el disco. Ambas son de uso exclusivamente local: Comfy Cloud las oculta porque el servidor gestiona la memoria de los modelos.

## Dónde difiere el menú

  * **Comfy Cloud** oculta las dos entradas de descarga. Todas las demás entradas se comportan como se describe aquí.
  * **Comfy Desktop** agrega entradas al submenú **Ayuda** : Guía del usuario de escritorio, Open DevTools, un submenú Abrir carpeta, Buscar actualizaciones y Reinstalar.



## Páginas relacionadas

  * [Resumen de la interfaz](https://docs.comfy.org/es/interface/overview)
  * [Atajos de teclado](https://docs.comfy.org/es/interface/shortcuts)
  * [Configuraciones de Comfy](https://docs.comfy.org/es/interface/settings/comfy)



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/interface/comfy-menu.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/interface/comfy-menu)

[Resumen de la interfaz](https://docs.comfy.org/es/interface/overview)[Recursos](https://docs.comfy.org/es/interface/assets)
