---
url: https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-video-to-motion/
title: Meshy Video to Motion: de un video de 2 a 60 segundos a una animaci\u00f3n 3D reutilizable en ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:46.415542+00:00
---

# Meshy Video to Motion: de un video de 2 a 60 segundos a una animación 3D reutilizable en ComfyUI - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-video-to-motion/

## En esta página

Volver arriba

  * En qué destaca Meshy Video to Motion
  * Flujo de trabajo Meshy Video to Motion
  * Lo que debes saber



Meshy

# Meshy Video to Motion: de un video de 2 a 60 segundos a una animación 3D reutilizable en ComfyUI

Copiar páginaCopiar página

Graba el movimiento de una persona desde un video de 2 a 60 segundos como clip reutilizable con Meshy: Video to Motion en ComfyUI para un personaje 3D bípedo.

Copiar páginaCopiar página

Meshy: Video to Motion registra el movimiento de una persona en un video y devuelve un clip de movimiento que `Meshy: Animate Model` puede reproducir en un personaje con rigging. El clip es independiente del personaje, así que un mismo movimiento puede reutilizarse en distintos modelos, y el nodo también devuelve el propio clip como un GLB.

## En qué destaca Meshy Video to Motion

  * **Movimiento a partir de metraje real** : filma a una persona y reutiliza el movimiento en un personaje sin animar nada con fotogramas clave
  * **Un clip que conservas** : el nodo devuelve `motion_task_id` para `Meshy: Animate Model` y el clip grabado como GLB
  * **Encuadre de cuerpo completo** : filma a una persona con todo el cuerpo dentro del encuadre y la cámara estable, para que la pose se vea con claridad en el personaje
  * **En lugar de la biblioteca de animaciones** : `motion_task_id` reemplaza a `action_id` en `Meshy: Animate Model`, así que una grabación abarca movimientos que la biblioteca estándar no tiene
  * **Cualquier personaje bípedo** : el clip se reproduce en cualquier personaje con rigging de tipo `biped`, no solo en la foto de partida de la plantilla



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

## Flujo de trabajo Meshy Video to Motion

Una foto y un video de baile. La plantilla convierte la foto en una malla texturizada, crea el rig de bípedo del personaje y lo anima con el clip grabado del video. Lo que guarda es el personaje animado, así que conecta la salida `GLB` del nodo a un nodo de guardado si también quieres el clip por separado. ![Flujo de trabajo Meshy Video to Motion: un bailarín callejero a la izquierda y el personaje animado con sudadera con capucha copiando la pose a la derecha](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_video_to_motion-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Meshy: Video to Motion” en la Biblioteca de plantillas

**Materiales de entrada**

## streetwear.png

Carga el archivo en el nodo `Load Image`. El personaje que recibe el movimiento

## street_dancer.mp4

Carga el archivo en el nodo `Load Video`. El movimiento que se va a grabar

Abrir la plantilla desde la Biblioteca de plantillas carga ambos archivos por ti. Importar el JSON descargado no lo hace, así que descárgalos y selecciona cada uno en su nodo de carga.

## Lo que debes saber

  * **Límites de video** : un clip necesita entre 2 y 60 segundos de video, con 300 a 4096 píxeles por lado; el nodo rechaza todo lo que quede fuera de ese rango
  * **Usa el clip en un plazo de 3 días** : un clip grabado es válido durante tres días desde que se crea, así que anima al personaje mientras siga vigente
  * **Solo rigs bípedos** : el personaje que reproduce el clip necesita un rig `biped` en `Meshy: Rig Model`, cuya otra opción es `quadruped`
  * **Facturación** : la ejecución se factura por segundo, así que un video más largo cuesta más
  * **Derechos** : graba solo videos sobre los que tengas derechos de uso
  * **Versión** : el flujo de trabajo necesita ComfyUI 0.49.0 o posterior

Para cambiar la forma de un modelo antes de animarlo, consulta [Meshy: Edit Model](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-edit-model). Para conocer los nodos de generación y el resto de las opciones de Meshy, consulta [Meshy 7.5](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-7-5).

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/meshy/meshy-video-to-motion.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/meshy/meshy-video-to-motion)

[Hy3D 3.0 (heredado)](https://docs.comfy.org/es/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[Edit Model](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-edit-model)
