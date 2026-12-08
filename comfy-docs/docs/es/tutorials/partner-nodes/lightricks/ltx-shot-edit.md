---
url: https://docs.comfy.org/es/tutorials/partner-nodes/lightricks/ltx-shot-edit/
title: LTX Video Shot Edit en ComfyUI: edita una toma desde fotogramas pintados - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:03.993853+00:00
---

# LTX Video Shot Edit en ComfyUI: edita una toma desde fotogramas pintados - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/lightricks/ltx-shot-edit/

## En esta página

Volver arriba

  * Flujo de trabajo de Shot Edit
  * Qué debes saber
  * Empezar



Lightricks

# LTX Video Shot Edit en ComfyUI: edita una toma desde fotogramas pintados

Copiar páginaCopiar página

Edita un clip finalizado con el nodo socio LTX Video Shot Edit: repinta el cambio en uno o dos fotogramas y LTX lo aplica a toda la toma.

Copiar páginaCopiar página

**LTX Video Shot Edit** toma un clip finalizado junto con una o más imágenes fijas editadas y propaga el cambio que muestran esas imágenes a lo largo de todo el plano: recolorear, eliminar, reemplazar, añadir, cambiar la iluminación o cambiar el estilo. El resultado conserva el tamaño, la frecuencia de cuadros, la cantidad de cuadros y el audio de la fuente, por lo que vuelve directamente a tu línea de tiempo. Este es un nodo de API en la nube de Lightricks. Requiere una cuenta de Comfy con créditos y no descarga ningún modelo. Consulta [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para conocer la tarifa por segundo.

## Flujo de trabajo de Shot Edit

La plantilla carga un clip finalizado, extrae un fotograma, lo envía a un nodo de imagen para repintarlo y luego devuelve el fotograma editado a LTX Video Shot Edit en el mismo número de fotograma. ![Vista previa del flujo de trabajo LTX Video Shot Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_shot_edit-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “Shot Edit: LTX VFX” en la Biblioteca de plantillas

Salida de ejemplo de la plantilla: la máscara del clip de muestra se elimina de cada fotograma. **Materiales de entrada**

## masked_woman_desert_golden_hour.mp4

Carga este archivo en el nodo `Load Video`. Es la toma que edita la plantilla.

## Qué debes saber

  * **Imágenes fijas** : 1 a 10. Una imagen fija en el fotograma 0 cubre una toma continua; añade una justo después de cada corte, y otra en la que un paneo revele contenido nuevo o el sujeto cambie de tamaño.
  * **Números de fotograma** : cuentan desde 0 y coinciden con `batch_index` del nodo de extracción de fotogramas, así que una imagen fija y su fotograma siempre coinciden.
  * **Intensidad de la edición** : 0.5 a 1.5, valor predeterminado 1.0. Por debajo de aproximadamente 0.85, la edición se desvanece de vuelta hacia la fuente; usa 1.3 a 1.4 para eliminar un objeto o cambiar el vestuario.
  * **Prompt** : requerido, hasta 5,000 caracteres. Describe el resultado en una oración corta, como `The jacket is bright green.` Las instrucciones largas de «mantener todo lo demás» arrastran la edición de vuelta hacia la fuente.
  * **Límites de la fuente** : 20 a 30 fps, hasta 241 fotogramas, como máximo 1920x1080 en cualquiera de las dos orientaciones. Una imagen fija cuya relación de aspecto difiera de la del clip se reescala al tamaño de fotograma del clip.



## Empezar

  1. Actualiza ComfyUI a la última versión.
  2. Abre la Biblioteca de plantillas, busca `Shot Edit: LTX VFX` y abre el flujo de trabajo.
  3. Define la marca de tiempo del fotograma que quieres cambiar, repinta ese fotograma y luego ejecuta todo el flujo de trabajo.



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

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/lightricks/ltx-shot-edit.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/lightricks/ltx-shot-edit)

[Kling Motion Control](https://docs.comfy.org/es/tutorials/partner-nodes/kling/kling-motion-control)[Ltx 2 5](https://docs.comfy.org/es/tutorials/partner-nodes/lightricks/ltx-2-5)
