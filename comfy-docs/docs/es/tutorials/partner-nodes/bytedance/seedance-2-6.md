---
url: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seedance-2-6/
title: Seedance 2.6 - Generaci\u00f3n de video con IA en 4K nativo - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:00:21.726131+00:00
---

# Seedance 2.6 - Generación de video con IA en 4K nativo - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seedance-2-6/

## En esta página

Volver arriba

  * En qué destaca Seedance 2.6
  * Flujos de trabajo disponibles
    * Texto a video (T2V)
    * Imagen a video (I2V)
    * Referencia a video (R2V)
    * Editar y extender video
  * Empezar



ByteDance

# Seedance 2.6 - Generación de video con IA en 4K nativo

Copiar páginaCopiar página

Genera clips de 30 segundos con audio sincronizado, 4K nativo, referencias multimodales y edición de video con Seedance 2.6 en ComfyUI

Copiar páginaCopiar página

Seedance 2.6 es el modelo de creación de video de ByteDance, anunciado el 16 de diciembre de 2026. En comparación con Seedance 2.5, representa la acción acelerada de forma más convincente, produce visuales más pulidos y sigue las indicaciones con mayor precisión. Genera clips de hasta 30 segundos en una sola pasada, con audio sincronizado, a 720p, 1080p o 4K nativo.

## En qué destaca Seedance 2.6

  * **Rendimiento en movimiento alto** : Representa acciones rápidas de forma más convincente que Seedance 2.5
  * **Calidad visual** : Genera imágenes más pulidas
  * **Adherencia al prompt** : Sigue el prompt con mayor precisión, incluido el orden y el momento de las acciones
  * **4K nativo** : Salidas de video en 720p, 1080p o 4K nativo a 24 fps
  * **Sincronía de audio y video** : Genera imagen y sonido juntos, con el audio activado de forma predeterminada
  * **Referencias multimodales** : Acepta hasta 30 imágenes de referencia, 10 clips de video y 10 clips de audio en una sola solicitud
  * **Edición y extensión** : Edita un clip existente o lo extiende hacia adelante o hacia atrás a partir de un prompt
  * **Duración** : Clips de 4 a 30 segundos en una sola generación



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

## Flujos de trabajo disponibles

### Texto a video (T2V)

Genera un clip a partir de un prompt, en 720p, 1080p o 4K, con sonido y música sincronizados.

## Ejecutar texto a video en Cloud

Prueba el flujo de trabajo de texto a video al instante en Comfy Cloud.

## Descargar el flujo de trabajo de texto a video

Descarga el JSON o busca “Seedance 2.6: Text to Video” en la biblioteca de plantillas.

  1. Escribe la toma en el **prompt**. Las líneas habladas van entre comillas dobles para dirigir el diálogo generado
  2. Establece `resolution` en `720p`, `1080p` o `4k`, luego elige `ratio` (`16:9` por defecto, `adaptive` disponible) y `duration` de 4 a 30 segundos
  3. Mantén `generate_audio` activado para renderizar sonido junto con la imagen, luego haz clic en **Queue**



### Imagen a video (I2V)

Anima una imagen para convertirla en una toma en movimiento. El flujo de trabajo usa **ByteDance Seedance 2.6 First-Last-Frame to Video** con la imagen como fotograma inicial. El nodo también acepta un fotograma final opcional para fijar ambos extremos de la toma, y la salida conserva la relación de aspecto del primer fotograma.

## Ejecutar Imagen a Video en la nube

Prueba al instante el flujo de trabajo de Imagen a Video en Comfy Cloud.

## Descargar flujo de trabajo de Imagen a Video

Descarga el JSON o busca “Seedance 2.6: Image to Video” en Template Library.

  1. Carga la imagen en `first_frame`. Conecta una segunda imagen a `last_frame` cuando la toma deba terminar en un fotograma específico
  2. Describe el movimiento, la cámara y el sonido en el **prompt**. El nodo no tiene un widget `ratio`: envía `adaptive`, así que la salida sigue la relación de aspecto propia del primer fotograma
  3. Elige la `resolution` y la `duration`, luego haz clic en **Queue**



### Referencia a video (R2V)

Guía un clip nuevo con medios de referencia. Las imágenes aportan sujetos, accesorios y escenarios, un clip presta su movimiento o su cámara, y el audio define la voz o la banda sonora. La salida incluye sonido sincronizado y diálogo con sincronización labial.

## Ejecutar Reference-to-Video en Cloud

Prueba el flujo de trabajo Reference-to-Video al instante en Comfy Cloud.

## Descargar el flujo de trabajo Reference-to-Video

Descarga el JSON o busca “Seedance 2.6: Reference to Video” en Template Library.

  1. Conecta los medios de referencia a los grupos **reference_images** , **reference_videos** y **reference_audios**. Una solicitud admite hasta 30 imágenes, 10 videos y 10 clips de audio. Cada video de referencia dura entre 2 y 30 segundos, y el total de videos de referencia, igual que el total de audio de referencia, permanece dentro de los 30 segundos
  2. Nombra cada referencia en el prompt: `@image1` es el primer espacio de imagen, `@image2` el segundo, `@video1` el primer clip y `@audio1` el primer audio
  3. Mantén `task_type` en `reference` para generar un clip nuevo. Deja `auto_downscale` habilitado para que un clip de referencia que excede el presupuesto de píxeles de la resolución seleccionada se redimensione en lugar de rechazarse
  4. Elige `resolution`, `ratio` y `duration`, y luego haz clic en **Queue**



### Editar y extender video

Edita un clip existente describiendo el cambio en lenguaje natural. Reemplaza a un sujeto, añade o elimina objetos, o cambia parte del fotograma. También puedes extender un clip hacia adelante o hacia atrás. El flujo de trabajo usa **ByteDance Seedance 2.6 Reference to Video** con `task_type` configurado en `edit`.

## Ejecutar edición de video en la nube

Prueba el flujo de trabajo de edición de video al instante en Comfy Cloud.

## Descargar flujo de trabajo de edición de video

Descarga el JSON o busca “Seedance 2.6: Video Editing” en Template Library.

  1. Conecta el clip que quieres editar a **reference_videos** , y las imágenes, clips o audio que deba usar como fuente a los grupos de referencia. Nómbralos en el prompt, por ejemplo `@video1` para el clip de origen y `@image1` para el personaje de reemplazo
  2. Mantén `task_type` en `edit`. El clip editado debe durar entre 4 y 30 segundos, y la salida conserva su duración y relación de aspecto, por lo que `duration` y `ratio` se ignoran
  3. Para extender un clip, define `task_type` en `extend` y escribe “extend forward”, “extend backward” o “continue” en el prompt. La salida contiene solo el segmento recién generado con la duración que definiste, y su relación de aspecto sigue la del clip de origen
  4. Elige `resolution` (720p, 1080p o 4k) y luego haz clic en **Queue**

La plataforma valida todos los valores de `task_type` excepto `auto` cuando envías la tarea, así que una configuración que no coincide genera un error antes de que empiece la generación. Con `auto`, el modelo lee la tarea del prompt y de las entradas, y una configuración que entra en conflicto con esa lectura solo falla después de que la generación haya comenzado.

## Empezar

  1. Actualiza ComfyUI a la última versión (0.49.3 o posterior)
  2. Ve a Template Library, busca `Seedance 2.6`



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/bytedance/seedance-2-6.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/bytedance/seedance-2-6)

[OmniHuman 2.0](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/omnihuman-2-0)[Seedance 2 5](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seedance-2-5)
