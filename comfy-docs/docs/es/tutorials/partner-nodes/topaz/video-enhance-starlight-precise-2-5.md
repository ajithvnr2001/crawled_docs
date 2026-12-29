---
url: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/
title: Topaz Starlight Precise 2.5 - Ampliaci\u00f3n de video con IA - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:03.300330+00:00
---

# Topaz Starlight Precise 2.5 - Ampliación de video con IA - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/

## En esta página

Volver arriba

  * Para qué sirve Topaz Starlight Precise 2.5
  * Salidas de ejemplo
  * Ejecutar Starlight Precise 2.5
    * Pasos para ejecutar
  * Empezar



Topaz

# Topaz Starlight Precise 2.5 - Ampliación de video con IA

Copiar páginaCopiar página

Amplía videos con Topaz Starlight Precise 2.5 en el nodo heredado de ComfyUI: salida 4K más nítida y menos artefactos para acción real.

Copiar páginaCopiar página

Topaz Starlight Precise 2.5 es un modelo de ampliación de video disponible en ComfyUI mediante los Nodos asociados de Topaz. Amplía videos hasta resolución 4K con una salida más nítida y menos artefactos.

Starlight Precise 2.5 ahora se ejecuta solo en el nodo heredado **Topaz Video Enhance (Legacy)**. La plantilla que solía incluir este modelo, `api_topaz_starlight_precise25`, fue redirigida y ahora ejecuta Starlight 2.7 en su preajuste de acción. Para los flujos de trabajo actuales, consulta [Topaz Starlight 2.7](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7) y [Topaz Starlight Fast 3](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3).

## Para qué sirve Topaz Starlight Precise 2.5

  * **Ampliación a 4K** : Amplía videos hasta resolución 4K
  * **Resultados más nítidos** : Salida más nítida con menos artefactos
  * **Material de acción real** : Menos artefactos lo hacen ideal para video de acción real
  * **Opciones de resolución** : Salida en FullHD (1080p) o 4K (2160p)



## Salidas de ejemplo

Ampliación de video con el modelo Starlight Precise 2.5, que muestra el resultado mejorado con mayor nitidez:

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

## Ejecutar Starlight Precise 2.5

Agrega el nodo **Topaz Video Enhance (Legacy)** desde la biblioteca de nodos, carga un clip antes de él y elige `Starlight Precise 2.5` en el menú desplegable `upscaler_model`. Ese mismo menú también incluye `Astra 2`, `Starlight (Astra) Fast`, `Starlight (Astra) Creative` y `Disabled`. Los modelos más recientes Starlight 2.7 y Starlight Fast 3 pertenecen al nodo actual **Topaz Video Enhance**.

### Pasos para ejecutar

  1. **Carga un video** : sube o selecciona tu clip en **LoadVideo**
  2. **Selecciona el upscaler** : establece `upscaler_model` en `Starlight Precise 2.5` en el nodo **Topaz Video Enhance (Legacy)** (`TopazVideoEnhanceV2`)
  3. **Establece la resolución** : `FullHD (1080p)` o `4K (2160p)`
  4. **Haz clic en Cola** : presiona `Ctrl+Enter` para ejecutar



## Empezar

  1. Actualiza ComfyUI a la última versión
  2. Agrega **Topaz Video Enhance (Legacy)** desde la biblioteca de nodos y establece `upscaler_model` en `Starlight Precise 2.5`



Última modificación el 29 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)

[Starlight 2.7](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)[Video Enhance Astra](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-astra)
