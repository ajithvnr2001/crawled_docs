---
url: https://docs.comfy.org/es/tutorials/partner-nodes/rodin/polygen/
title: Rodin 3D Smart Low-Poly en ComfyUI: mallas low-poly de 2,000 tri\u00e1ngulos a partir de 5 fotos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:46.594288+00:00
---

# Rodin 3D Smart Low-Poly en ComfyUI: mallas low-poly de 2,000 triángulos a partir de 5 fotos - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/rodin/polygen/

## En esta página

Volver arriba

  * Para qué sirve Rodin 3D Smart Low-Poly
  * Flujo de trabajo de Rodin 3D Smart Low-Poly
  * Qué debes saber



Rodin

# Rodin 3D Smart Low-Poly en ComfyUI: mallas low-poly de 2,000 triángulos a partir de 5 fotos

Copiar páginaCopiar página

Mallas 3D low-poly limpias en ComfyUI con Rodin 3D Smart Low-Poly: de 1 a 5 fotos, un prompt o un modelo, texturas PBR nuevas y tu límite de triángulos.

Copiar páginaCopiar página

Rodin 3D Smart Low-Poly reconstruye un objeto detallado como una malla low-poly limpia. Ingresas de una a cinco fotos, un prompt de texto, el task id de una ejecución de Rodin Gen-2.5 o un modelo que ya tengas, y obtienes un GLB, FBX, OBJ o STL con texturas nuevas. El presupuesto de triángulos es un número que tú defines, así que el resultado queda dentro de un límite de tiempo real o de motor de juego, en lugar de ser lo que el remallador haya elegido.

## Para qué sirve Rodin 3D Smart Low-Poly

  * **Cuatro formas de empezar** : de una a cinco fotos del mismo objeto, un prompt de texto, un id de tarea de Rodin Gen-2.5, o un archivo GLB, FBX, OBJ, STL o USDZ que proporciones
  * **Un presupuesto de triángulos que tú defines** : `face_count` va de 200 a 10,000 triángulos y tiene 4,000 por defecto, con un quad que cuenta como dos
  * **Tres estilos de topología** : `Quad` para bucles uniformes que se deforman bien, `Triangle` para la malla triangulada sin procesar, y `NGon` para superficies planas formadas por menos caras
  * **Texturas nuevas** : materiales `PBR` o `Shaded` con cinco presupuestos de textura desde `extreme-low` hasta `extreme-high`, a 2K con resolución `Basic` y 4K con `High`
  * **La textura original cuando existe** : con `source` en `3D model`, `transfer_texture` traslada los mapas propios del modelo en lugar de hornear otros nuevos
  * **Formatos que conservan la topología** : `fbx` y `obj` conservan quads y n-gons, mientras que `glb` y `stl` siempre almacenan triángulos. `obj` y `stl` vienen sin texturas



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

## Flujo de trabajo de Rodin 3D Smart Low-Poly

Entran fotos, sale una malla low-poly. La plantilla carga una foto de una cámara de telémetro vintage y solicita 2,000 triángulos, así que el resultado es una malla facetada con una textura PBR nueva. Cambia el visor a la vista de malla en un editor 3D para inspeccionar la topología. ![Flujo de trabajo de Rodin 3D Smart Low-Poly: una cámara de telémetro vintage mostrada como render texturizado en un lado y como malla low-poly facetada en el otro](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_polygen-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Rodin 3D: Smart Low-Poly” en la biblioteca de plantillas

**Material de entrada**

## rangefinder.png

Carga la imagen en el nodo `Load Image`. El objeto que hay que reconstruir

Al abrir la plantilla desde la biblioteca de plantillas, la imagen se carga automáticamente. Al importar el JSON descargado no se carga, así que descarga `rangefinder.png` y selecciónalo en el nodo `Load Image`.

## Qué debes saber

  * **`source`** : `images` toma de 1 a 5 vistas del mismo objeto y cuantas más vistas haya, más se acerca la silueta al original; `text` toma un prompt de hasta 1,024 caracteres; `Rodin task` toma el id de tarea de un nodo Rodin Gen-2.5 y vuelve a generar las texturas a partir de las imágenes o el prompt de esa tarea; y `3D model` toma un archivo con orientación +Y hacia arriba, o +Z hacia arriba para STL
  * **Solo geometría** : `material` establecido en `None` devuelve la malla por sí sola e ignora las configuraciones de textura
  * **Advertencia sobre transferencia de textura** : un modelo creado con el material `Shaded` se ve negro cuando `transfer_texture` le transfiere la textura. Usa `source` `Rodin task` para esos casos
  * **Tamaño de textura** : `texture_mode` en `extreme-high` eleva los tamaños 2K y 4K a 6K y 12K. `uhd_texture` mejora el detalle fino y duplica la textura de color base, excepto en `extreme-high`; déjalo desactivado si el resultado muestra artefactos
  * **NGon devuelve menos** : una malla `NGon` suele volver por debajo del `face_count` que pediste
  * **Semilla** : no se envía a Rodin. Cámbiala para ejecutar el nodo de nuevo con las mismas entradas
  * **Versión** : el flujo de trabajo necesita ComfyUI 0.49.3 o posterior

Para aplicar rigging al resultado low-poly con un esqueleto y una animación predeterminada, consulta [Rigging 3D de Rodin](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/rigging). Para los nodos de generación que crean un modelo desde cero, consulta [Generación de modelos de Rodin](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/model-generation).

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/rodin/polygen.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/rodin/polygen)

[Nodos de textura](https://docs.comfy.org/es/tutorials/partner-nodes/patina/material-generation)[Rigging](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/rigging)
