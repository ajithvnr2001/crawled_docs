---
url: https://docs.comfy.org/es/tutorials/partner-nodes/creatify/boreal-h3/
title: Creatify Boreal-H3 en ComfyUI: anuncios de video de 15 segundos con sonido, hasta 2K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:45.332915+00:00
---

# Creatify Boreal-H3 en ComfyUI: anuncios de video de 15 segundos con sonido, hasta 2K - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/creatify/boreal-h3/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * Configuraciones de generación compartidas por las tres plantillas
  * Creatify Boreal-H3: texto a video
  * Creatify Boreal-H3: Imagen a video
  * Creatify Boreal-H3: referencia a video
  * Otros nodos de Creatify



Creatify

# Creatify Boreal-H3 en ComfyUI: anuncios de video de 15 segundos con sonido, hasta 2K

Copiar páginaCopiar página

Anuncios de video con Creatify Boreal-H3 en ComfyUI: texto a video, imagen a video con inicio y fin, o referencia a video de hasta 12 imágenes, videos y audios.

Copiar páginaCopiar página

**Creatify Boreal-H3** es el modelo H3 de Creatify con entrenamiento posterior para anuncios de video. Genera un clip con sonido sincronizado a partir de un prompt, opcionalmente iniciando desde un primer fotograma y, opcionalmente, terminando en un último fotograma, o construye la escena a partir de imágenes, videos y audio de referencia. El modelo se ejecuta en los servidores de Creatify a través de Comfy API. No se descarga nada y no se usa ninguna GPU local; necesitas una cuenta de Comfy con créditos, y cada render se factura según la resolución y la duración.

Para usar los Nodos asociados, debes asegurarte de haber iniciado sesión correctamente y de estar utilizando un entorno de red permitido. Consulta la sección [Descripción general de los Nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/overview) de la documentación para conocer los requisitos específicos de uso de los Nodos asociados.

Estos nodos necesitan una compilación actual de ComfyUI. Si no aparecen en el menú de nodos, [Actualizar ComfyUI](https://docs.comfy.org/es/installation/update_comfyui).

## Aspectos destacados del modelo

  * **Anuncios por defecto** : el modelo está post-entrenado con material comercial, y la reescritura de prompt `ads` puede añadir líneas habladas a un guion
  * **Imagen y sonido juntos** : un solo render devuelve el video con su diálogo, ambiente o música ya en la pista
  * **Tres formas de empezar** : desde un prompt, desde un primer frame (con un último frame opcional) o desde medios de referencia
  * **Hasta 12 referencias** : nueve imágenes, tres videos y tres clips de audio en un mismo prompt, cada uno identificado por su nombre
  * **Clips de 1 a 15 segundos** : de 1 a 14 segundos en 2k
  * **Tres resoluciones** : 768p, 1088p y 2k



## Configuraciones de generación compartidas por las tres plantillas

  * **Resolución** : `768p` (predeterminado), `1088p` o `2k`
  * **Duración** : de 1 a 15 segundos, o hasta 14 segundos en 2k. Las plantillas inician entre 5 y 8 segundos
  * **Relación de aspecto** : `auto`, `16:9`, `9:16`, `1:1`, `4:3` o `3:4`. Un primer fotograma conectado fuerza `auto`, porque el video sigue la relación de aspecto de esa imagen
  * **Mejora del prompt** : `auto` y `ads` reescriben el prompt como un anuncio de video y pueden agregar líneas habladas, `general` lo reescribe para cualquier otro video, y `none` renderiza el prompt tal como está escrito. Las tres plantillas incluyen `none`
  * **Semilla** : el nodo solo la usa para decidir si se vuelve a ejecutar. Creatify elige su propia aleatoriedad, así que volver a ejecutar con las mismas entradas puede producir un video distinto



## Creatify Boreal-H3: texto a video

Sigue a dos intérpretes desde una mirada discreta entre bastidores, cruzando el telón rojo, hasta un teatro de ópera repleto. El prompt lleva todo el anuncio: el sujeto, la acción, la cámara y cualquier diálogo.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Creatify Boreal-H3: Text to Video” en Template Library

Esta plantilla no requiere archivos de entrada. Asigna a cada plano un rango de tiempo dentro de la duración que establezcas, repite los detalles de vestuario y escenario entre planos e indica qué llena la pantalla en cada corte. Deja vacías ambas entradas de fotograma.

## Creatify Boreal-H3: Imagen a video

Empieza con una foto de dos amigos en un convertible y haz un corte a una vista panorámica de la Riviera. La plantilla anima la imagen y mantiene `aspect_ratio` en `auto`.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Creatify Boreal-H3: Image to Video” en la biblioteca de plantillas

**Materiales de entrada**

## boreal_riviera.png

Carga esta imagen en la imagen inicial. Es el primer fotograma del video.

Al abrir la plantilla desde la biblioteca de plantillas, el archivo se carga automáticamente. Si en su lugar importas el JSON descargado, descarga `boreal_riviera.png` y selecciónalo en el nodo de imagen inicial. Este nodo también acepta un último fotograma: conecta ambos y el movimiento transcurre entre las dos imágenes fijas. Un último fotograma necesita un primer fotograma, y un primer fotograma necesita `aspect_ratio` en `auto`. Describe primero qué se mueve y después cómo un plano da paso al siguiente.

## Creatify Boreal-H3: referencia a video

Combina un farero de fieltro y una sala del farol a partir de dos imágenes en una escena de stop-motion. Las referencias guían la escena sin fijar su primer ni último fotograma.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Creatify Boreal-H3: Reference to Video” en la biblioteca de plantillas

**Materiales de entrada**

## boreal_keeper.png

El farero de fieltro. En el prompt se le menciona como `@Image1`

## boreal_lens.png

La sala del farol. En el prompt se le menciona como `@Image2`

Abrir la plantilla desde la biblioteca de plantillas carga ambos archivos automáticamente. Si en su lugar importas el JSON descargado, descarga los dos archivos y selecciónalos en los dos nodos de imagen. **Nombrar las referencias en el prompt** Nombra cada referencia por su tipo y número, en el orden de conexión: `@Image1` a `@Image9`, `@Video1` a `@Video3` y `@Audio1` a `@Audio3`. El nodo comprueba el prompt frente a lo que hay conectado y se detiene con un error cuando una etiqueta nombra una entrada que no está presente.

  * Se requiere al menos una imagen o un video. Se aceptan hasta 12 referencias en total, y hasta 9 de ellas pueden ser imágenes
  * Los videos de referencia deben durar al menos 1 segundo cada uno, y se facturan hasta 15 segundos de video de referencia en total. Su sonido se conserva cuando el prompt pide continuarlo, y una nueva línea en el prompt lo reemplaza
  * El audio de referencia guía la voz en lugar de dictar las palabras, y la música instrumental puede convertirse en la banda sonora
  * `aspect_ratio` en `auto` sigue a la primera imagen de referencia, o al primer video de referencia cuando no hay ninguna imagen conectada



## Otros nodos de Creatify

**Creatify Aurora 2.0 Avatar** convierte una foto junto con un clip de voz o de canción en un video en el que la persona habla o canta. Tanto este como los nodos de Boreal-H3 se describen en la [página de descripción general de Creatify](https://docs.comfy.org/es/tutorials/partner-nodes/creatify/creatify-video). Boreal-H3 cobra según la resolución y la duración, y las referencias conectadas aumentan el costo. Consulta [Precios de nodos socios](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para ver los créditos actuales.

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/creatify/boreal-h3.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/creatify/boreal-h3)

[Crystal Video Upscale](https://docs.comfy.org/es/tutorials/partner-nodes/clarityai/crystal-video-upscale)[Creatify](https://docs.comfy.org/es/tutorials/partner-nodes/creatify/creatify-video)
