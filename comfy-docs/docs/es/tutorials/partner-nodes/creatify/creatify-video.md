---
url: https://docs.comfy.org/es/tutorials/partner-nodes/creatify/creatify-video/
title: Creatify en ComfyUI: anuncios en video con Boreal-H3 y avatares Aurora 2.0 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:24.529628+00:00
---

# Creatify en ComfyUI: anuncios en video con Boreal-H3 y avatares Aurora 2.0 - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/creatify/creatify-video/

## En esta página

Volver arriba

  * Boreal-H3: Text to Video
  * Boreal-H3: Referencia a video
  * Aurora 2.0: Avatar
  * Referencia de la API



Creatify

# Creatify en ComfyUI: anuncios en video con Boreal-H3 y avatares Aurora 2.0

Copiar páginaCopiar página

Ejecuta Creatify en ComfyUI con tres nodos asociados: Boreal-H3 de texto, fotograma y referencia a video hasta 2k, y avatares Aurora 2.0 que hablan y cantan.

Copiar páginaCopiar página

Creatify es una plataforma de anuncios en video con IA. Tres nodos asociados incorporan dos de sus modelos a ComfyUI: **Boreal-H3** , un modelo H3 entrenado posteriormente para anuncios en video, y **Aurora 2.0** , que convierte una foto junto con un clip de voz o de canción en un video de una persona que habla o canta. Los tres flujos de trabajo de Boreal-H3 tienen su propia página: [Creatify Boreal-H3](https://docs.comfy.org/es/tutorials/partner-nodes/creatify/boreal-h3). Los tres se ejecutan en los servidores de Creatify mediante la API de Comfy. No se descarga nada ni se usa una GPU local; necesitas una cuenta de Comfy con créditos. Cada render se factura según la resolución y la duración.

Para usar los Nodos asociados, debes asegurarte de haber iniciado sesión correctamente y de estar utilizando un entorno de red permitido. Consulta la sección [Descripción general de los Nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/overview) de la documentación para conocer los requisitos específicos de uso de los Nodos asociados.

Estos nodos necesitan una versión reciente de ComfyUI. Si no aparecen en el menú de nodos, [actualiza ComfyUI](https://docs.comfy.org/es/installation/update_comfyui).

## Boreal-H3: Text to Video

Añade el nodo **Creatify Boreal-H3 Video** y describe el anuncio en el prompt: sujeto, acción, cámara y cualquier línea hablada. La resolución es 768p (predeterminada), 1088p o 2k, y los clips duran de 1 a 15 segundos, o 14 segundos en 2k. `prompt_enhancement` reescribe tu prompt a la forma con la que el modelo trabaja mejor. `auto` y `ads` lo reescriben como un anuncio de video y pueden añadir líneas habladas, `general` lo reescribe para cualquier otro video, y `none` lo renderiza tal como se escribió. Conecta un primer fotograma para animarlo, o un primer y un último fotograma para terminar en una imagen elegida. Un primer fotograma fuerza `aspect_ratio` a `auto`, porque el video sigue la relación de aspecto de la propia imagen.

## Boreal-H3: Referencia a video

Agrega el nodo **Creatify Boreal-H3 Reference to Video** para construir la escena a partir de medios de referencia. Nombra cada referencia en el prompt como `@Image1` a `@Image9`, `@Video1` a `@Video3`, o `@Audio1` a `@Audio3`, en el orden de conexión.

  * Se requiere al menos una imagen o un video. Se aceptan hasta 12 referencias en total.
  * Los videos de referencia necesitan al menos 1 segundo cada uno y se facturan hasta 15 segundos en conjunto. Su sonido se mantiene cuando el prompt pide continuarlo; una nueva línea en el prompt lo reemplaza.
  * El audio de referencia guía la voz en lugar de dictar las palabras, y la música instrumental puede convertirse en la banda sonora.
  * `aspect_ratio` en `auto` sigue la primera imagen de referencia, o el primer video de referencia cuando no hay ninguna imagen conectada.



## Aurora 2.0: Avatar

Agrega el nodo **Creatify Aurora 2.0 Avatar** y carga un retrato y un clip de voz o canción. El clip dura lo mismo que el audio y mantiene el audio sin cambios.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Creatify Aurora 2.0: Talking Avatar” en Template Library

**Materiales de entrada**

## glitter_girl_portrait.png

Retrato de frente. El video mantiene su relación de aspecto

## glitter_girl_speech.flac

Pista de voz de 10 segundos. El clip dura exactamente lo mismo

Si abres la plantilla desde Template Library, se cargan ambos archivos automáticamente. Si en su lugar importas el JSON descargado, descarga los dos archivos y selecciónalos en los nodos de imagen y audio.

  * La foto necesita al menos 256 píxeles por lado y una relación entre 1:4 y 4:1. El video mantiene esa relación.
  * El audio puede durar hasta 60 segundos, o 14 segundos en 2k, así que usa 1080p para clips más largos.
  * La resolución es 480p, 720p (predeterminada), 1080p o 2k.
  * `text_prompt` es opcional y puede describir la escena, la cámara, la iluminación, la expresión o el movimiento.

Aurora 2.0 cobra por segundo de audio. Su salida no es reproducible: `seed` solo decide si el nodo se vuelve a ejecutar.

## Referencia de la API

Los nodos replican los endpoints de la API de Creatify: [Boreal-H3](https://docs.creatify.ai/api-documentation/boreal/model-boreal-h3) y [Aurora 2.0](https://docs.creatify.ai/api-documentation/aurora/model-aurora-2).

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/creatify/creatify-video.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/creatify/creatify-video)

[Creatify Boreal-H3](https://docs.comfy.org/es/tutorials/partner-nodes/creatify/boreal-h3)[Recast Pro](https://docs.comfy.org/es/tutorials/partner-nodes/fal/recast-pro)
