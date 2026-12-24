---
url: https://docs.comfy.org/es/tutorials/partner-nodes/viggle/viggle-remix/
title: Viggle Video Remix en ComfyUI: cambia el protagonista de un clip por un personaje, hasta 90 segundos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.445736+00:00
---

# Viggle Video Remix en ComfyUI: cambia el protagonista de un clip por un personaje, hasta 90 segundos - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/viggle/viggle-remix/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * Video Remix: Viggle
  * Video Remix: Viggle Transparent
  * Qué debes saber
  * Empezar
  * Páginas relacionadas



Viggle

# Viggle Video Remix en ComfyUI: cambia el protagonista de un clip por un personaje, hasta 90 segundos

Copiar páginaCopiar página

Cambia el protagonista del video por un personaje de una imagen con Viggle Video Remix en ComfyUI: hasta 90 s, V3/V4, variante transparente con salida WebM alfa.

Copiar páginaCopiar página

**Viggle Video Remix** reemplaza a la persona principal de un clip con un personaje de una sola imagen. El clip conserva su movimiento y su ritmo, así que la actuación se mantiene y cambia el personaje que la interpreta. Solo se cambia a la persona que está frente a la cámara: las demás personas en la toma permanecen. Es un nodo de API en la nube: necesita una cuenta de Comfy con créditos y no descarga archivos de modelo localmente. Se incluyen dos plantillas, una que conserva la escena original y otra que devuelve el personaje con una máscara para que puedas exportar un video transparente.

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

## Aspectos destacados del modelo

  * **Basta con una imagen del personaje** : sin rig, sin referencia de varias vistas y sin prompt de texto
  * **El movimiento proviene del clip** : se conserva lo que hace el intérprete, incluidos sus gestos y su ritmo
  * **Dos versiones del modelo** : `V4` conserva las proporciones y los detalles propios del personaje, mientras que `V3` lo adelgaza hacia proporciones humanas
  * **Clips de hasta 90 segundos** : el nodo estándar admite hasta un minuto y medio, y la variante transparente, hasta un minuto
  * **Fondo original o plano** : conserva la escena en la que se grabó el clip o pinta un solo color sólido detrás del personaje
  * **Salida transparente** : la variante transparente añade una máscara para poder componer la actuación sobre cualquier fondo



## Video Remix: Viggle

Transfiere una danza contemporánea a un intérprete con una chaqueta plateada mientras mantienes el escenario azul medianoche. La plantilla ejecuta el modelo `V4` con el fondo original.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Video Remix: Viggle” en la biblioteca de plantillas

**Materiales de entrada**

## viggle_midnight_stage.mp4

Carga este video en `LoadVideo`. El clip que aporta el movimiento y el ritmo

## viggle_silver_jacket.png

Carga esta imagen en `LoadImage`. El personaje que reemplaza a la persona

Abrir la plantilla desde la biblioteca de plantillas carga ambos archivos automáticamente. Si, en cambio, importas el JSON descargado, descarga los dos archivos y selecciónalos en `LoadVideo` y `LoadImage`. **Elegir una versión y un fondo** Mantén `model` en `V4` para conservar las proporciones del personaje. Prueba `V3` cuando una silueta más humana se ajuste mejor al movimiento. Establece `background` en `original` para conservar la escena en la que se grabó el clip, o en `solid` y elige un color para colocar al personaje sobre un fondo plano. La plantilla guarda un MP4. **Para un movimiento más estable** Usa una imagen nítida del personaje de cuerpo entero y un clip con un solo intérprete. Mantén visibles las manos y los pies, y elige ropa opaca y ajustada: la tela transparente y las extremidades superpuestas son lo que provoca parpadeo y bordes distorsionados.

## Video Remix: Viggle Transparent

Transfiere una pose de victoria a un piloto de carreras y exporta un WebM con un canal alfa real. La variante transparente devuelve los fotogramas y una máscara en lugar de un video finalizado. ![Vista previa del flujo de trabajo de Viggle Video Remix transparente](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix_transparent-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Video Remix: Viggle Transparent” en Template Library

**Materiales de entrada**

## viggle_victory.mp4

Cárgalo en `LoadVideo`. El clip que aporta el movimiento y los tiempos

## viggle_podium_driver.png

Cárgalo en `LoadImage`. El personaje que reemplaza a la persona

Abrir la plantilla desde Template Library carga ambos archivos por ti. Si en cambio importas el JSON descargado, descarga los dos archivos y selecciónalos en `LoadVideo` y `LoadImage`. El nodo devuelve fotogramas a color a 25 fps más una máscara en la que el blanco marca el fondo. Ambas salidas llegan a **Unir imagen con alfa** , que vuelve transparentes las áreas blancas, y **Guardar WEBM** escribe el archivo. Mantén `vp9` y 25 fps en **Guardar WEBM** : el clip no lleva audio y es posible que un reproductor muestre negro detrás del personaje. Coloca el WebM sobre una capa de color en un editor compatible con alfa para comprobar los bordes.

## Qué debes saber

Límite| Video Remix| Video Remix Transparent  
---|---|---  
Duración del clip| 0.5 a 90 segundos| 0.5 a 60 segundos  
Tamaño del clip| hasta 100 MB| hasta 100 MB  
Imagen de personaje| exactamente una| exactamente una  
Salida| un video, escena original o color sólido| fotogramas a 25 fps más una máscara  
Versiones del modelo| `V4` (predeterminada) o `V3`| `V4` (predeterminada) o `V3`  
  
  * **A quién se reemplaza** : a la persona principal, cerca del frente y el centro del encuadre. Las demás personas permanecen en la escena
  * **Tamaños impares** : un clip con ancho o alto impar se recorta un píxel antes de subirlo
  * **Una imagen por ejecución** : un lote de imágenes se rechaza, así que elige una
  * **Semilla** : solo decide si el nodo se vuelve a ejecutar. Los resultados siguen siendo no deterministas, así que la misma semilla da una nueva toma
  * **Créditos** : ambos nodos cobran según la duración de salida



## Empezar

  1. Actualiza ComfyUI a 0.48.0 o posterior: ambas plantillas de Remix usan estos nodos
  2. Ve a Template Library y busca `Viggle`
  3. Carga un clip y una imagen de personaje, elige la versión del modelo y el fondo, luego haz clic en **Queue**



## Páginas relacionadas

  * [Viggle Remake](https://docs.comfy.org/es/tutorials/partner-nodes/viggle/viggle-remake): reemplaza personas en un clip con hasta diez personajes, en tres modos y con clips guía de hasta 60 segundos
  * [Precios de los nodos de socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) y [límites de concurrencia](https://docs.comfy.org/es/tutorials/partner-nodes/concurrency-limits)



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/viggle/viggle-remix.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/viggle/viggle-remix)

[Vidu Q4 Preview](https://docs.comfy.org/es/tutorials/partner-nodes/vidu/vidu-q4-preview)[Viggle Remake](https://docs.comfy.org/es/tutorials/partner-nodes/viggle/viggle-remake)
