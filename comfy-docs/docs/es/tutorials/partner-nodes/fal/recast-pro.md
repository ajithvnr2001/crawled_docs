---
url: https://docs.comfy.org/es/tutorials/partner-nodes/fal/recast-pro/
title: Recast Pro en ComfyUI: reemplaza personas de un video con fotos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:35.182883+00:00
---

# Recast Pro en ComfyUI: reemplaza personas de un video con fotos - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/fal/recast-pro/

## En esta página

Volver arriba

  * Recast Pro: Reemplazo de personaje
  * Qué debes saber
  * Controles del nodo
  * Empezar



fal

# Recast Pro en ComfyUI: reemplaza personas de un video con fotos

Copiar páginaCopiar página

Reemplaza una o dos personas o animales en un clip de 5 a 45 s por personajes de tus fotos con Recast Pro en ComfyUI, con movimiento y audio.

Copiar páginaCopiar página

**Recast Pro** reemplaza a una o dos personas o animales en un video por los que aparecen en tus fotos. El clip conserva su movimiento, la cámara, los cortes y el audio original. Es un nodo de API en la nube: necesita una cuenta de Comfy con créditos y no descarga archivos de modelo de forma local.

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

## Recast Pro: Reemplazo de personaje

Carga un clip y una o más fotos, describe el reemplazo y el nodo genera un video nuevo con el sonido original.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Recast Pro: Character Replacement” en la Biblioteca de plantillas

**Materiales de entrada**

## singer_on_stage.mp4

Cárgalo en el nodo `LoadVideo`. De 5 a 45 segundos, al menos 256 x 256

## singer_recast_reference.png

Cárgalo en el nodo `LoadImage`. `@Image1` en el prompt

## Qué debes saber

  * **Nombra las fotos en el prompt** : haz referencia a cada foto como `@Image1`, `@Image2`, etc. en el orden de conexión. Nombra todas las fotos conectadas o ninguna; nombrar solo algunas genera un error.
  * **Uno o dos sujetos** : el nodo reemplaza como máximo a dos personas o animales por ejecución. Sin un prompt, todas las fotos deben mostrar a la misma persona o animal, y la primera foto reemplaza al sujeto principal.
  * **Atuendos** : con `keep_original_outfit` activado se conserva el vestuario de la fuente. Si está desactivado, la nueva persona aún podría conservar la ropa de la fuente, a menos que el prompt pida el atuendo de las fotos, por ejemplo `including outfits from @Image1`.
  * **Límites** : el video dura de 5 a 45 segundos a 256 x 256 o más. Las fotos de referencia deben ser de al menos 256 x 256 y tener una relación de aspecto de 0,4 a 2,5. El prompt admite hasta 20.000 caracteres.



## Controles del nodo

Control| Valores| Efecto  
---|---|---  
`video`| clip| Material de origen, de 5 a 45 segundos, de al menos 256 x 256  
`reference_images`| 1 a 10 fotos| La nueva persona o animal, o los dos nuevos  
`prompt`| texto, opcional| Quién se convierte en quién. Nombra las fotos como `@Image1` a `@Image10`  
`keep_original_outfit`| activado o desactivado, desactivado por defecto| Activado conserva el vestuario de las personas reemplazadas  
`resolution`| `480p`, `720p`, `1080p`| Resolución de salida, `720p` por defecto. Coincide con la del clip de origen  
`seed`| entero| Solo para volver a ejecutar. Los resultados siguen siendo no deterministas  
  
## Empezar

  1. Actualizar ComfyUI a una compilación nocturna posterior a 0.49.1: el nodo Recast Pro no está incluido en 0.49.1 ni en compilaciones anteriores. En Desktop, establece el canal de actualización en **Latest on GitHub**
  2. Ve a Template Library y busca `Recast Pro`
  3. Carga un clip y tus fotos, escribe el swap en el prompt, elige una `resolution` y luego haz clic en **Queue**



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/fal/recast-pro.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/fal/recast-pro)

[Creatify](https://docs.comfy.org/es/tutorials/partner-nodes/creatify/creatify-video)[Gemini Omni Flash 1.2](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-omni-flash-1-2)
