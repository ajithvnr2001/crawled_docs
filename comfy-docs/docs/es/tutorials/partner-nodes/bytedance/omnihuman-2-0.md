---
url: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/omnihuman-2-0/
title: ByteDance OmniHuman 2.0 en ComfyUI: avatar parlante a partir de un retrato - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:15.022562+00:00
---

# ByteDance OmniHuman 2.0 en ComfyUI: avatar parlante a partir de un retrato - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/omnihuman-2-0/

## En esta página

Volver arriba

  * OmniHuman 2.0: avatar parlante
  * Lo que debes saber



ByteDance

# ByteDance OmniHuman 2.0 en ComfyUI: avatar parlante a partir de un retrato

Copiar páginaCopiar página

Convierte un retrato y una pista de audio en un video con sincronización labial usando el nodo socio ByteDance OmniHuman 2.0 en ComfyUI.

Copiar páginaCopiar página

ByteDance OmniHuman 2.0 anima un retrato fijo a partir de una pista de voz o de canción. El nodo devuelve un video de la misma duración que el audio, con sincronización labial, parpadeos y movimiento de cabeza generados a partir de la imagen.

Para usar los Nodos asociados, debes asegurarte de haber iniciado sesión correctamente y de estar utilizando un entorno de red permitido. Consulta la sección [Descripción general de los Nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/overview) de la documentación para conocer los requisitos específicos de uso de los Nodos asociados.

  * Usuarios locales

  * Usuarios de Cloud




Asegúrate de que tu ComfyUI esté actualizado.

  * [Descargar ComfyUI](https://www.comfy.org/download)
  * [Guía de actualización](https://docs.comfy.org/es/installation/update_comfyui)

Los flujos de trabajo de esta guía se encuentran en las [Plantillas de flujos de trabajo](https://docs.comfy.org/es/interface/features/template). Si no los encuentras en las plantillas, es posible que tu ComfyUI esté desactualizado.Si faltan nodos al cargar un flujo de trabajo, estas son las posibles razones:

  1. No estás usando la última versión de ComfyUI (versión nocturna)
  2. Algunos nodos fallaron al importarse durante el inicio



  * [Cloud](https://cloud.comfy.org) se actualizará después del lanzamiento estable de ComfyUI.

Por lo tanto, si notas que falta algún nodo central en este documento, puede deberse a que los nuevos nodos centrales aún no se han publicado en la última versión estable. Espera al próximo lanzamiento estable.

## OmniHuman 2.0: avatar parlante

Un retrato más una pista de audio se convierten en un video de esa persona hablando o cantando. El clip mantiene el encuadre del retrato, y un prompt corto puede dirigir los gestos, la emoción y la cámara. Si hay varias personas en el encuadre, indica quién habla, por ejemplo: “Only the woman on the right is speaking.” Una pista de diálogo con dos voces se reparte automáticamente entre dos personas en pantalla. ![Vista previa del flujo de trabajo ByteDance OmniHuman 2.0: avatar parlante](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_omnihuman_2_0-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “ByteDance OmniHuman 2.0: Talking Avatar” en la Biblioteca de plantillas

Salida de ejemplo de la plantilla: un retrato narrando un pasaje breve. **Materiales de entrada**

## curly_hair_portrait.png

Cárgalo en el nodo `LoadImage`. Un retrato de frente

## window_notes_narration.mp3

Cárgalo en el nodo `LoadAudio`. La voz o la canción que mueve la boca

## Lo que debes saber

  * **Límites de la imagen** : al menos 300 px por lado, relación de aspecto entre 1:2.5 y 2.5:1.
  * **Límites del audio** : de 4 a 300 segundos. El video dura lo mismo que el audio, redondeado hacia arriba a segundos enteros.
  * **Semilla** : solo controla si el nodo se vuelve a ejecutar. Los resultados no son deterministas, así que la misma semilla no produce el mismo video.
  * **Guía del prompt** : mantén el prompt corto y no escribas las palabras habladas, porque el audio ya las contiene. Si hay varias personas en el encuadre, indica quién habla.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/bytedance/omnihuman-2-0.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/bytedance/omnihuman-2-0)

[Flux Video Upscale](https://docs.comfy.org/es/tutorials/partner-nodes/black-forest-labs/flux-video-upscale)[Seedance 2 5](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seedance-2-5)
