---
url: https://docs.comfy.org/es/tutorials/partner-nodes/rodin/rigging/
title: Rodin 3D Rigging en ComfyUI: rigging autom\u00e1tico de personajes 3D y 220 animaciones predefinidas - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.000135+00:00
---

# Rodin 3D Rigging en ComfyUI: rigging automático de personajes 3D y 220 animaciones predefinidas - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/rodin/rigging/

## En esta página

Volver arriba

  * Para qué sirve Rodin 3D Rigging
  * Flujo de trabajo de rigging 3D de Rodin
  * Qué debes saber



Rodin

# Rodin 3D Rigging en ComfyUI: rigging automático de personajes 3D y 220 animaciones predefinidas

Copiar páginaCopiar página

Añade esqueleto, pesos de skin y animación a un personaje 3D en ComfyUI con Rodin 3D Rigging, desde un task id de Rodin Gen-2.5 o un modelo propio.

Copiar páginaCopiar página

El rigging 3D de Rodin añade un esqueleto y pesos de skin a un personaje o criatura en 3D, y puede reproducir una animación predefinida sobre él. Acepta el id de tarea de una ejecución de Rodin Gen-2.5 o un archivo 3D que proporciones, y devuelve un GLB o FBX con rigging. Nada se define con keyframes: elige el rig y, si quieres movimiento, elige la animación.

## Para qué sirve Rodin 3D Rigging

  * **Rig desde una tarea o un archivo** : enlaza el `rodin_task_id` de un nodo Rodin Gen-2.5, o proporciona un personaje GLB, FBX, OBJ, STL o USDZ que esté erguido y mire hacia adelante
  * **Seis preajustes de esqueleto** : `auto` elige el que mejor se ajusta, y `human`, `quadruped`, `bird`, `dragon` y `kaiju` te permiten elegir el rig tú mismo
  * **Animaciones incluidas** : 220 clips humanos, 187 para cuadrúpedos y 7 para aves. `none` devuelve un rig sin movimiento aplicado
  * **Bucles en el sitio** : `in_place` mantiene una caminata o una carrera en el mismo lugar en vez de avanzar
  * **Exportaciones para motores** : GLB o FBX para cualquier esqueleto, además de exportaciones FBX dirigidas a esqueletos de Unreal Engine 5, Unity y ActorCore
  * **Dos métodos de skinning** : `core` de forma predeterminada, con `shell` disponible para cuando partes de la superficie se estiran o se rompen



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

## Flujo de trabajo de rigging 3D de Rodin

De una foto a un personaje animado. Rodin Gen-2.5 construye el modelo a partir de una imagen de cuerpo completo y lo guarda como `api_rodin3d_rigging_base`; después, el nodo de rigging añade un esqueleto humanoide, pesos de skin y un ciclo de caminata, y guarda un segundo GLB. Ambas llamadas a la API tienen costo. ![Flujo de trabajo de rigging 3D de Rodin: un personaje de cuerpo completo con un traje de carreras, creado a partir de una sola foto y con rigging humano](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_rigging-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Rodin 3D: Rigging” en Template Library

**Material de entrada**

## racer.png

Carga la imagen en el nodo `Load Image`. Una imagen de cuerpo completo de un personaje erguido y de frente a la cámara

Abrir la plantilla desde Template Library carga la imagen automáticamente. Importar el JSON descargado no lo hace, así que descarga `racer.png` y selecciónala en el nodo `Load Image`.

## Qué debes saber

  * **Una sola fuente exactamente** : conecta `rodin_task_id` o `model_3d`. El nodo rechaza ambos a la vez y también rechaza que no haya ninguno
  * **Dónde está la animación** : `animation` aparece una vez que eliges un esqueleto distinto de `auto`. La plantilla elige `human` con `walking (human_000089)` e `in_place` desactivado
  * **Esqueletos de motor** : `fbx (Unreal Engine 5)`, `fbx (Unity)` y `fbx (ActorCore)` necesitan `rodin_task_id` de un modelo Gen-2.5. Los modelos creados en modo Fast, o con `polygon_count` establecido en `2K-Triangle` o `20K-Triangle`, no son compatibles
  * **FBX desde un archivo** : con `model_3d`, FBX rompe las texturas de los modelos que tienen mapas de normales, metálico o rugosidad. Usa `glb` o enlaza un id de tarea en lugar de un archivo
  * **Orientación** : el personaje que proporciones debe ser una sola figura erguida mirando hacia adelante, con `+Y` hacia arriba y `+Z` hacia adelante, o `+Z` hacia arriba y `-Y` hacia adelante para STL
  * **Reutilizar un GLB con rig** : desconecta `rodin_task_id`, carga el archivo en `Load 3D` y conéctalo a `model_3d`; luego ejecuta solo el guardado del modelo con rig
  * **Semilla** : no se envía a Rodin. Cámbiala para ejecutar el nodo de nuevo con las mismas entradas
  * **Versión** : el flujo de trabajo necesita ComfyUI 0.49.3 o posterior

Para reconstruir primero un modelo como malla low-poly, consulta [Rodin 3D Smart Low-Poly](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/polygen). Para los nodos de generación que crean un personaje desde cero, consulta [Generación de modelos de Rodin](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/model-generation).

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/rodin/rigging.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/rodin/rigging)

[Smart Low-Poly](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/polygen)[Generación de modelos](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/model-generation)
