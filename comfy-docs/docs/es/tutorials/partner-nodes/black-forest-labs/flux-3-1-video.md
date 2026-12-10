---
url: https://docs.comfy.org/es/tutorials/partner-nodes/black-forest-labs/flux-3-1-video/
title: FLUX 3.1 Video en ComfyUI: texto, imagen y referencias a video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-10T23:50:05.967192+00:00
---

# FLUX 3.1 Video en ComfyUI: texto, imagen y referencias a video - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/black-forest-labs/flux-3-1-video/

## En esta página

Volver arriba

  * En qué destaca FLUX 3.1 Video
  * Úsalo
  * Texto a video
  * Imagen a video
  * Referencias a video
  * Ajustes
  * Notas sobre el prompt y las referencias
  * Empezar



Black Forest Labs

# FLUX 3.1 Video en ComfyUI: texto, imagen y referencias a video

Copiar páginaCopiar página

Ejecuta FLUX 3.1 Video en ComfyUI para texto a video, imagen a video y referencias a video, con audio sincronizado de hasta 20 segundos

Copiar páginaCopiar página

FLUX 3.1 Video es el modelo de video de Black Forest Labs, disponible en ComfyUI como Nodos de Socio. Convierte un prompt en una toma continua con audio sincronizado, y también puede partir de un fotograma que tú proporciones o tomar indicaciones de hasta ocho referencias. Tres nodos cubren las tres tareas, y cada uno incluye una plantilla.

## En qué destaca FLUX 3.1 Video

  * **Audio sincronizado** : cada clip incluye ambiente, efectos, voz o música, dirigidos desde el mismo prompt
  * **Tres formas de entrada** : solo texto, un fotograma inicial, o hasta ocho referencias compuestas por imágenes, clips y audio
  * **Modo calidad o rápido** : `quality` maneja mejor las referencias y el detalle fino; `fast` responde antes y cuesta menos por segundo
  * **Duración y encuadre** : de 5 a 20 segundos, relaciones de aspecto de 9:21 a 21:9 y de 720p a 2160p
  * **Referencias con nombre** : nombra cada referencia en el prompt como `@Image1`, `@Video1` o `@Audio1`
  * **Una toma continua** : el nodo expande tu prompt en una sola toma con movimiento, física y sonido en lugar de una secuencia de clips



## Úsalo

## Llámalo desde código

Llámalo por HTTP a través de Comfy Router, con fragmentos de Python, TypeScript, Swift y cURL para copiar y pegar

Estos nodos se ejecutan a través de la API de Black Forest Labs, así que necesitan una cuenta de Comfy con créditos y no descargan ningún modelo local. Consulta [Precios de los Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para conocer las tarifas por segundo y [Límites de concurrencia](https://docs.comfy.org/es/tutorials/partner-nodes/concurrency-limits) para saber cuántas solicitudes puedes tener en curso.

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

## Texto a video

Genera un clip solo a partir de un prompt. No se requieren archivos de entrada.

## Descargar flujo de trabajo

Descarga el JSON o busca “FLUX 3.1 Video: Text to Video” en la Biblioteca de plantillas

  1. Escribe la toma en **FLUX 3.1 Text to Video** , incluido lo que hace la cámara y cómo suena la escena
  2. Ajusta `mode` en `quality` o `fast` y luego elige `aspect_ratio`, `duration` y `resolution`
  3. Haz clic en **Queue**



## Imagen a video

La imagen que conectas se convierte en el fotograma inicial, y el prompt dirige lo que se mueve a partir de ahí.

## Descargar flujo de trabajo

Descarga el JSON o busca “FLUX 3.1 Image to Video” en la Biblioteca de plantillas

  1. Carga el fotograma en `start_frame`
  2. Describe cómo se mueve la escena y cómo suena. Indica qué permanece quieto, para que el fotograma que proporcionaste no se desplace
  3. Ajusta el encuadre para que coincida con la imagen (`1:1` para un fotograma cuadrado, `3:4` o `9:16` para uno vertical) y luego elige `duration` y `resolution`
  4. Haz clic en **Queue**



## Referencias a video

Dirige un clip a partir de referencias. Las imágenes aportan sujetos y escenarios, un clip presta su movimiento o se edita en su lugar, y el audio se convierte en la banda sonora o la voz.

## Descargar flujo de trabajo

Descarga el JSON o busca “FLUX 3.1 Video: Reference to Video” en la Biblioteca de plantillas

  1. Conecta las referencias en los grupos **images** , **videos** o **audios**. Las ranuras Autogrow añaden una entrada a la vez, hasta ocho referencias en total
  2. Dirígete a ellas en el prompt por posición: `@Image1` es la primera ranura de imagen, `@Image2` la segunda, `@Video1` el primer clip, `@Audio1` el primer audio
  3. Asigna a cada referencia una función en una sola frase, por ejemplo “@Image1 es el piloto, @Image2 es el lugar, @Image3 es el oponente”
  4. Mantén `mode` en `quality` cuando las referencias importan. La pasada con referencias conserva mejor sus diseños que `fast`
  5. Haz clic en **Queue**

La plantilla incluye tres referencias de imagen conectadas en este orden, así que el prompt puede nombrar un sujeto, un escenario y un segundo personaje. Cambiar una referencia significa reemplazar la imagen en su ranura; la numeración del prompt se mantiene igual.

## Ajustes

Ajuste| Qué hace  
---|---  
`mode`| `quality` para el mejor resultado, sobre todo con referencias; `fast` responde antes y cuesta menos por segundo  
`aspect_ratio`| `auto` elige un encuadre a partir del prompt y las entradas, o define uno de `9:21` a `21:9`  
`duration`| Duración del clip en segundos, de `5` a `20`  
`resolution`| `720p`, `1080p`, `1440p` o `2160p`. Los tamaños son múltiplos de 32, así que `720p` en 16:9 se renderiza a 1280 por 704  
`safety_tolerance`| Tolerancia de moderación de 0 a 4, donde 0 es la más estricta  
`seed`| Solo sirve para volver a ejecutar. FLUX elige su propia semilla, así que el mismo valor puede devolver un clip diferente  
  
## Notas sobre el prompt y las referencias

  * **Primero el lenguaje llano, después la expansión.** El nodo pide “what you want, in plain language”, y el prompt se interpreta y se expande antes de generar
  * **Describe el sonido por separado.** El ambiente, la música y la voz se describen por separado, así que el audio en capas vuelve limpio
  * **Nombra las referencias por número.** Llama a cada una `@Image1`, `@Video1` o `@Audio1`. El nodo de referencias acepta de 1 a 8 referencias, usa solo los primeros 20 segundos de un clip de referencia y hasta 60 segundos de audio de referencia
  * **`auto` se resuelve a partir del prompt y de las entradas.** Define `aspect_ratio` de forma explícita cuando el encuadre tenga que coincidir con una imagen inicial
  * **Los tamaños son múltiplos de 32.** En 16:9, `720p` se renderiza a 1280 by 704
  * **`seed` solo decide si el nodo se vuelve a ejecutar.** FLUX elige su propia semilla, así que el mismo valor puede devolver un clip distinto



## Empezar

  1. Actualiza ComfyUI a la última versión (0.48.2 o posterior)
  2. Abre la Biblioteca de plantillas y busca `FLUX 3.1 Video`
  3. Arrastra una plantilla al lienzo, reemplaza las entradas de muestra si las tiene y luego haz clic en **Queue**



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/black-forest-labs/flux-3-1-video.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/black-forest-labs/flux-3-1-video)

[Flux 3 Max](https://docs.comfy.org/es/tutorials/partner-nodes/black-forest-labs/flux-3-max)[Flux 3 Video](https://docs.comfy.org/es/tutorials/partner-nodes/black-forest-labs/flux-3-video)
