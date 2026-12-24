---
url: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/hyperion-3/
title: Topaz Hyperion 3 en ComfyUI: conversi\u00f3n de video SDR a HDR y de 8 bits a 10 bits - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.340362+00:00
---

# Topaz Hyperion 3 en ComfyUI: conversión de video SDR a HDR y de 8 bits a 10 bits - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/hyperion-3/

## En esta página

Volver arriba

  * En qué destaca Topaz Hyperion 3
  * Topaz Hyperion 3
    * Hyperion 3 HDR: SDR a HDR
    * Hyperion 3 Bit-Depth: SDR de 8 bits a 10 bits
    * Controles
    * Pasos para ejecutar
  * Empezar



Topaz

# Topaz Hyperion 3 en ComfyUI: conversión de video SDR a HDR y de 8 bits a 10 bits

Copiar páginaCopiar página

Convierte video SDR a HDR de 10 bits o SDR de 8 bits a SDR de 10 bits con Topaz Hyperion 3 en ComfyUI, manteniendo la resolución y la frecuencia de cuadros.

Copiar páginaCopiar página

Topaz Hyperion 3 es un modelo de conversión de video disponible en ComfyUI a través de los Nodos asociados de Topaz. Cambia el color y la profundidad de bits de un clip sin modificar su resolución ni su frecuencia de cuadros. Un modo convierte material SDR en HDR de 10 bits; el otro eleva SDR de 8 bits a SDR de 10 bits. Ambos modos funcionan en el nodo **Topaz Hyperion Video HDR & Bit Depth**.

## En qué destaca Topaz Hyperion 3

  * **HDR desde SDR** : Convierte video SDR a HDR de 10 bits usando PQ y primarias BT.2020
  * **10 bits sin HDR** : Eleva video de 8 bits a 10 bits y lo mantiene en SDR, listo para gradación de color
  * **Limpieza de banding** : La reducción de banding suaviza cielos y degradados que muestran escalones visibles
  * **Controles de artefactos independientes** : La reducción de ruido y de compresión tienen cada una su propio deslizador
  * **Mismo tamaño, misma velocidad** : La salida conserva la resolución de la fuente y la frecuencia de cuadros
  * **Clips largos** : Acepta hasta 9000 cuadros de entrada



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

## Topaz Hyperion 3

Ambas plantillas ejecutan el mismo nodo y solo difieren en el valor de `model`, así que elige el modo en el menú desplegable. `Hyperion 3 HDR` no tiene configuraciones adicionales; `Hyperion 3 Bit-Depth` agrega tres controles deslizantes.

### Hyperion 3 HDR: SDR a HDR

Convierte un clip SDR a HDR de 10 bits con su resolución y frecuencia de cuadros originales.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “SDR → HDR: Topaz Hyperion 3” en Template Library

Establece `model` en `Hyperion 3 HDR` y envía un clip SDR. Un video que ya sea HDR se rechaza, con una sugerencia de usar el modo Bit-Depth en su lugar. Revisa el archivo guardado en una pantalla HDR, ya que una pantalla estándar lo muestra plano.

### Hyperion 3 Bit-Depth: SDR de 8 bits a 10 bits

Eleva un clip SDR de 8 bits a SDR de 10 bits y suaviza las bandas que aparecen en los degradados.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “8-bit → 10-bit SDR: Topaz Hyperion 3” en Template Library

La salida sigue siendo SDR, así que se reproduce donde se reproducía la fuente. Usa un reproductor de 10 bits para evaluar si los degradados quedaron suaves. La eliminación de bandas es el control deslizante que debes mover primero; la eliminación de ruido y de compresión limpia artefactos distintos en una fuente granulada o muy comprimida.

### Controles

Control| Qué hace  
---|---  
`model`| `Hyperion 3 HDR` para SDR a HDR, `Hyperion 3 Bit-Depth` para SDR de 8 bits a 10 bits  
`banding_removal`| Modo Bit-Depth. 0 a 1, predeterminado 0.5. Suaviza escalones en cielos y degradados  
`noise_removal`| Modo Bit-Depth. 0 a 1, predeterminado 0. Intensidad de reducción de ruido  
`compression_removal`| Modo Bit-Depth. 0 a 1, predeterminado 0.5. Reduce artefactos de bloque de una fuente comprimida  
  
La resolución y la frecuencia de cuadros se copian de la entrada, así que aquí no se aplica upscale a nada. `Hyperion 3 HDR` necesita al menos 10 cuadros, y ambos modos aceptan hasta 9000 cuadros de entrada. El archivo guardado es un MP4 codificado como H265 Main10 con la pista de audio conservada.

### Pasos para ejecutar

  1. **Cargar un video** : sube o selecciona tu clip en **LoadVideo**
  2. **Elegir el modo** : establece `model` en **Topaz Hyperion Video HDR & Bit Depth** como `Hyperion 3 HDR` o `Hyperion 3 Bit-Depth`
  3. **Ajustar artefactos** (modo Bit-Depth): ajusta `banding_removal`, `noise_removal` y `compression_removal`
  4. **Haz clic en Queue** : presiona `Ctrl+Enter` para ejecutar



## Empezar

  1. Actualiza ComfyUI a 0.50.0 o una versión más reciente
  2. Ve a Template Library y busca `SDR → HDR: Topaz Hyperion 3` u `8-bit → 10-bit SDR: Topaz Hyperion 3`



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/topaz/hyperion-3.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/topaz/hyperion-3)

[Topaz Labs](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/overview)[Starlight Fast 3](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)
