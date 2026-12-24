---
url: https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-edit-model/
title: Meshy Edit Model en ComfyUI: cambia la forma de una malla 3D con una frase y 5 vistas de referencia - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:45.559817+00:00
---

# Meshy Edit Model en ComfyUI: cambia la forma de una malla 3D con una frase y 5 vistas de referencia - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-edit-model/

## En esta página

Volver arriba

  * Qué hace bien Meshy Edit Model
  * Flujo de trabajo de Meshy Edit Model
  * Qué debes saber



Meshy

# Meshy Edit Model en ComfyUI: cambia la forma de una malla 3D con una frase y 5 vistas de referencia

Copiar páginaCopiar página

Cambia la forma de un modelo 3D en ComfyUI con Meshy: Edit Model. Carga un GLB sin textura o un task id, describe el cambio en una frase y añade hasta 5 vistas.

Copiar páginaCopiar página

Meshy: Edit Model cambia la forma de un modelo que ya tienes. Toma un GLB sin textura y hermético o el id de tarea de un modelo de Meshy sin textura, hasta cinco vistas de referencia y una frase que describa el cambio, y devuelve un nuevo GLB sin textura de alta densidad. Solo edita la geometría, así que el color y los materiales quedan a cargo de `Meshy: Texture Model`.

## Qué hace bien Meshy Edit Model

  * **Ediciones de forma a partir de una frase** : añade, elimina, agranda o modifica la forma de una parte, como alas en la espalda de un robot. Todo el modelo puede desplazarse, así que una solicitud concreta y acotada mantiene el resto más cerca del original
  * **Vistas de referencia** : hasta cinco imágenes muestran cómo debe verse el cambio; por ejemplo, una vista trasera de las alas que quieres
  * **Dos formas de apuntar al modelo** : el ID de tarea de un modelo Meshy sin texturizar, o un GLB que cargas tú mismo
  * **Color en un paso más** : la salida `meshy_task_id` del nodo alimenta `Meshy: Texture Model` sin cambios, y el texturizado acepta el resultado sin texturizar tal como está
  * **ID de tarea reutilizable** : la edición devuelve su propio ID de tarea, así que una edición posterior puede partir de esta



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

## Flujo de trabajo de Meshy Edit Model

La plantilla edita un robot sin texturas. Carga el GLB del robot, proporciona una referencia de la vista trasera de las alas que se van a añadir y pide alas en flecha y un jetpack compacto mientras el casco, el torso y las extremidades permanecen como están. El modelo editado se guarda como un GLB nuevo. ![Flujo de trabajo de Meshy Edit Model: la figura de robot sin texturas que edita la plantilla](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_edit_model-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Meshy: Edit Model” en la Biblioteca de plantillas

**Materiales de entrada**

## meshy_orbit_robot.glb

Cárgalo en el nodo `Load 3D (Advanced)`. El robot sin texturas que vas a editar

## meshy_wing_reference.png

Cárgala en el nodo `Load Image`. La vista trasera que muestra las alas que se van a añadir

Abrir la plantilla desde la Biblioteca de plantillas carga ambos archivos por ti. Importar el JSON descargado no lo hace, así que descárgalos y selecciona cada uno en su nodo de carga.

## Qué debes saber

  * **Una entrada a la vez** : conecta exactamente uno de `model_3d` y `meshy_task_id`
  * **Solo sin texturas y con malla cerrada** : Meshy rechaza los archivos con texturas y los que tienen agujeros. También rechaza los resultados de Smart Topology y los modelos low-poly
  * **Las referencias son opcionales** : conecta hasta cinco imágenes en total. Para una edición solo de texto, desconecta la entrada de imagen y describe el cambio en el prompt
  * **Longitud del prompt** : una oración, como máximo 600 caracteres
  * **Tamaño del resultado** : el GLB devuelto no tiene texturas y es high-poly, lo que lo deja por encima del límite de rigging. `Meshy: Rig Model` lo rechaza, así que, si necesitas un rig, aplícale primero un remesh
  * **Cobro** : la edición y el texturizado son ejecuciones separadas y se cobran por separado
  * **Semilla** : no se envía a Meshy. Cámbiala para volver a ejecutar la edición con las mismas entradas
  * **Versión** : el flujo de trabajo necesita ComfyUI 0.49.0 o posterior

Si, en cambio, quieres animar al personaje editado, consulta [Meshy: Video to Motion](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-video-to-motion). Para los nodos de generación y el resto de las opciones de Meshy, consulta [Meshy 7.5](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-7-5).

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/meshy/meshy-edit-model.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/meshy/meshy-edit-model)

[Video to Motion](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-video-to-motion)[Meshy 7.5](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-7-5)
