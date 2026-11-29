---
url: https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-image-to-relief/
title: Meshy Image to Relief en ComfyUI: de una foto a un modelo 3D tallado - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-29T16:04:39.189572+00:00
---

# Meshy Image to Relief en ComfyUI: de una foto a un modelo 3D tallado - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-image-to-relief/

## En esta página

Volver arriba

  * Flujo de trabajo de Image to Relief
  * Preparar la pieza
  * Salidas
  * Límites



Meshy

# Meshy Image to Relief en ComfyUI: de una foto a un modelo 3D tallado

Copiar páginaCopiar página

Convierte una foto en un modelo 3D en bajorrelieve y un mapa de profundidad de 16 bits con Meshy Image to Relief en ComfyUI para impresión 3D, láser y CNC.

Copiar páginaCopiar página

El nodo socio Meshy Image to Relief convierte una foto frontal en una malla en bajorrelieve y un mapa de profundidad de 16 bits. La altura del relieve sigue el brillo de la foto, así que una imagen oscura sobre un fondo claro queda elevada. Eso lo convierte en una herramienta para impresión 3D, grabado láser y tallado CNC, más que en una forma de modelar un objeto desde todos los ángulos.

## Flujo de trabajo de Image to Relief

![Flujo de trabajo de Meshy Image to Relief](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_image_to_relief-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Meshy: Image to Relief” en la Biblioteca de plantillas

## Descargar imagen de entrada de ejemplo

Obtén la imagen de ejemplo para este flujo de trabajo.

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

## Preparar la pieza

  1. Carga una imagen frontal. Coloca un sujeto oscuro sobre un fondo claro y aplana cualquier transparencia sobre blanco primero
  2. Elige `relief_type`: `low` talla 3 mm para grabado láser, CNC y placas; `high` talla 6 mm para piezas impresas en 3D
  3. Define `size_mm` para el lado más largo de la foto en el modelo (de 20 a 250 mm) y elige `emboss` o `engrave`
  4. Elige una `base`: `plate` añade una placa de respaldo con `base_thickness_mm`, `none` elimina el fondo
  5. Define `bend` como `off`, `convex` o `concave` para envolver el relieve alrededor de un cilindro
  6. Conecta las salidas que necesites y luego haz clic en **Run**



## Salidas

Conecta solo lo que necesites. Meshy genera y descarga los formatos conectados a las salidas: GLB, STL, OBJ, FBX, USDZ, 3MF, el mapa de profundidad o una renderización de vista previa.

  * El mapa de profundidad es de 16 bits. Guárdalo con **Save Image (Advanced)** como PNG de 16 bits para un mapa de altura de láser o CNC
  * `mesh_resolution` va de 512 a 2048 y establece la densidad de la malla. Con 1024 el GLB ocupa unos 50 MB, y una curvatura lo duplica aproximadamente
  * `color_mapping` colorea el GLB, OBJ, FBX y USDZ a partir de la foto. STL y 3MF permanecen en blanco



## Límites

  * La altura proviene del brillo: un fondo recargado u oscuro aplana el relieve
  * Una imagen por llamada, solo en alzado frontal. Para construir un objeto en redondo, usa la función Image to 3D de [Meshy 7](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-7) en su lugar
  * La semilla solo decide si el nodo se vuelve a ejecutar. Los resultados no son reproducibles



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/meshy/meshy-image-to-relief.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/meshy/meshy-image-to-relief)

[Hunyuan3D 3 0](https://docs.comfy.org/es/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[Topología inteligente T2.5](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-t2-5)
