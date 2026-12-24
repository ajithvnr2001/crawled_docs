---
url: https://docs.comfy.org/es/tutorials/partner-nodes/meta/muse-image-2/
title: Muse Image 2.0 en ComfyUI: generaci\u00f3n y edici\u00f3n de im\u00e1genes con IA de 2.5MP - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:46.219882+00:00
---

# Muse Image 2.0 en ComfyUI: generación y edición de imágenes con IA de 2.5MP - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/meta/muse-image-2/

## En esta página

Volver arriba

  * Lo que Muse Image 2.0 hace bien
  * Usarla
  * Flujos de trabajo
    * Muse Image 2.0: Texto a imagen
    * Muse Image 2.0: Edición de imágenes



Meta

# Muse Image 2.0 en ComfyUI: generación y edición de imágenes con IA de 2.5MP

Copiar páginaCopiar página

Muse Image 2.0 en ComfyUI: texto a imagen de unos 2.5 MP en 13 relaciones de aspecto y auto, y edición por instrucciones con hasta 10 imágenes de referencia.

Copiar páginaCopiar página

Meta Muse Image 2.0 es la versión actual del modelo Muse Image de Meta, y ComfyUI lo ejecuta mediante los mismos dos Nodos asociados que antes: Meta Muse Image Text to Image para generar y Meta Muse Image Edit para edición basada en instrucciones. Ambos nodos incluyen un selector `model` que muestra `muse-image-2.0` junto a `muse-image-1.0`, así que cambiar de versión es cuestión de un solo widget. Las imágenes se generan a unos 2.5 megapíxeles. Las plantillas de la versión 1.0 están documentadas en la página [Muse Image](https://docs.comfy.org/es/tutorials/partner-nodes/meta/muse-image).

## Lo que Muse Image 2.0 hace bien

  * **Generación y edición con los mismos dos nodos** : `Meta Muse Image Text to Image` genera una imagen a partir de un prompt, y `Meta Muse Image Edit` convierte imágenes de referencia más una instrucción en una imagen nueva
  * **Alrededor de 2.5 megapíxeles por imagen** : el tamaño de salida se deriva de la relación de aspecto que eliges, con aproximadamente 2.5 megapíxeles
  * **13 relaciones de aspecto más`auto`**: desde 2:1 hasta 1:2, incluidas 21:9 y 9:21. En la generación, `auto` permite que el modelo elija el encuadre a partir del prompt; en una edición, `auto` conserva la relación de aspecto de la entrada
  * **Edición con múltiples referencias** : conecta de 1 a 10 imágenes y nómbralas en el prompt como `@Image1`, `@Image2` y así sucesivamente, numeradas en el orden de conexión. Una entrada por lotes cuenta una vez por imagen, y una etiqueta sin una entrada correspondiente hace fallar la ejecución
  * **Fuerza de razonamiento** : `high` planifica más antes de renderizar, `low` gasta menos. El texto de ayuda del campo de prompt indica que el modelo razona sobre el prompt y puede usar primero su búsqueda web y de imágenes integrada
  * **Sin interruptores de herramientas en 2.0** : los tres conmutadores avanzados que 1.0 expone para búsqueda web, búsqueda de imágenes y ejecución de código no forman parte de la opción de 2.0



## Usarla

Ambas plantillas son plantillas de API en la nube: requieren una cuenta de Comfy con créditos, no descargan archivos de modelo y necesitan ComfyUI 0.49.4 o una versión más reciente. Consulta [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para ver las tarifas por modelo y [Límites de concurrencia](https://docs.comfy.org/es/tutorials/partner-nodes/concurrency-limits) para saber cuántas solicitudes puedes tener en curso.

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

## Flujos de trabajo

### Muse Image 2.0: Texto a imagen

Genera una imagen a partir de un prompt de texto. El prompt de ejemplo construye profundidad capa por capa: flores en primer plano, una figura en el centro y balcones detrás de ella, con la cámara justo por encima de la línea de agua. ![Una mujer con un amplio vestido burdeos sin tirantes, de pie entre lirios blancos flotantes en el agua turquesa de una sala de palacio barroco dorado en ruinas](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_meta_muse_image_2_t2i.png)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Muse Image 2.0: Text to Image” en Template Library

La plantilla viene con `model` establecido en `muse-image-2.0` y sin archivos de entrada, así que el prompt es lo único que debes escribir. El valor de `seed` solo activa una nueva solicitud: la API no tiene parámetro de semilla, por lo que el mismo prompt devuelve una imagen diferente en cada ejecución.

### Muse Image 2.0: Edición de imágenes

Edita o combina hasta 10 imágenes de referencia con una instrucción; aquí se convierte un retrato de estudio en arte de papel recortado en capas, manteniendo la identidad y la expresión de la persona. **Materiales de entrada**

## Imagen de entrada: saffron_studio_portrait.png

Un primer plano de retrato de estudio de una mujer con un cuello alto acanalado de color amarillo azafrán sobre un fondo azul pizarra

Abrir la plantilla desde Template Library carga el retrato automáticamente; si importas el JSON descargado, descarga `saffron_studio_portrait.png` y selecciónalo en el nodo `LoadImage`. ![El mismo retrato reconstruido como un relieve de papel recortado en capas, con un fondo coral mate y hojas de papel azul cobalto desplegándose alrededor de la silueta](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_meta_muse_image_2_edit.png)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Muse Image 2.0: Image Edit” en Template Library

Conecta las imágenes de referencia a las entradas `image_1` a `image_10`; el prompt se refiere a ellas como `@Image1`, `@Image2` y así sucesivamente en el orden de conexión. Indica qué debe permanecer fijo antes de describir el cambio, para que la edición conserve el rostro, la pose y el encuadre que deseas.

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/meta/muse-image-2.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/meta/muse-image-2)

[Magnific Creative Tools](https://docs.comfy.org/es/tutorials/partner-nodes/magnific/magnific-creative-tools)[Muse Image](https://docs.comfy.org/es/tutorials/partner-nodes/meta/muse-image)
