---
url: https://docs.comfy.org/es/tutorials/partner-nodes/viggle/viggle-remake/
title: Viggle Remake en ComfyUI: reemplaza personas con personajes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:35.000906+00:00
---

# Viggle Remake en ComfyUI: reemplaza personas con personajes - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/viggle/viggle-remake/

## En esta página

Volver arriba

  * Remake de video: Viggle
  * Modos
  * Lo que debes saber
  * Otros nodos de Viggle
  * Empezar



Viggle

# Viggle Remake en ComfyUI: reemplaza personas con personajes

Copiar páginaCopiar página

Reemplaza personas de un clip por personajes de imágenes en ComfyUI con Viggle Remake: clips de 5 a 60 s, tres modos y salida a 24 fps.

Copiar páginaCopiar página

**Viggle Remake** reemplaza a las personas de un video con personajes de imágenes. El clip conserva su movimiento, cámara, sincronización y audio, así que la actuación se mantiene y el reparto cambia. Es un nodo de API en la nube: necesita una cuenta de Comfy con créditos y no descarga archivos de modelo localmente.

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

## Remake de video: Viggle

La plantilla reemplaza a un bailarín en un clip corto con una imagen de personaje en modo `planner`.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Video Remake: Viggle” en la biblioteca de plantillas

**Materiales de entrada**

## viggle_remake_ballet_driving.mp4

Cárgalo en el nodo `LoadVideo`. El clip guía, de 5 a 16 segundos

## viggle_remake_goose_character.png

Cárgala en el nodo `LoadImage`. El personaje que reemplaza a la persona

## Modos

Modo| Duración del clip| Salida| Cómo diriges la edición  
---|---|---|---  
`planner` (predeterminado)| 5 a 16 segundos| Aproximadamente 736p, hasta 10 personajes| `targets` tiene una línea por personaje en el orden de conexión, nombrando a la persona a la que reemplaza  
`normal`| 5 a 16 segundos| 480p, la opción más económica, un personaje| Solo la imagen del personaje. Sin prompt de texto  
`agent`| 5 a 60 segundos| Aproximadamente 736p, hasta 10 personajes| `instruction` describe la edición en palabras sencillas  
  
  * **Planner** : escribe una línea por personaje, por ejemplo `the dancer in the white dress`. Deja `targets` vacío para reemplazar a la persona principal con el personaje 1; los demás personajes quedan sin usar.
  * **Normal** : el modo más rápido y económico. Puede cambiar el estilo de la escena, así que úsalo para borradores en lugar de para un intercambio limpio.
  * **Agent** : una instrucción como `replace the dancer in white with the first character` ejecuta toda la edición. Acepta clips de conducción de hasta 60 segundos.



## Lo que debes saber

  * **Límites** : el clip de conducción puede pesar hasta 100 MB. `normal` y `planner` aceptan clips de 5 a 16 segundos; `agent` acepta clips de 5 a 60 segundos. La salida es de 24 fps y dura lo mismo que el clip de conducción.
  * **Tamaños impares** : una fuente con ancho o alto impar se recorta en un píxel antes de subirse.
  * **Semilla** : solo decide si el nodo se vuelve a ejecutar. Los resultados siguen siendo no deterministas, así que la misma semilla da una nueva toma, no una copia.



## Otros nodos de Viggle

**Viggle Video Remix** y **Viggle Video Remix (Transparent)** reemplazan a la persona principal de un clip con un personaje de una sola imagen, sin usar plantilla. Agrégalos desde la Biblioteca de nodos. `model` elige `V4` (predeterminado, conserva las proporciones y los detalles del personaje) o `V3` (adelgaza al personaje hacia proporciones humanas). **Viggle Video Remix** acepta clips de hasta 90 segundos y devuelve un video con la escena original o un color de fondo sólido. La variante transparente acepta clips de hasta 60 segundos y devuelve fotogramas a 25 fps más una máscara para **Join Image with Alpha** y **Save WEBM**.

## Empezar

  1. Actualiza ComfyUI a la versión 0.47.4 o más reciente: este flujo de trabajo usa el nodo Viggle Remake
  2. Ve a Template Library y busca `Viggle`
  3. Carga un clip y una imagen de personaje, configura el modo y sus campos, y luego haz clic en **Queue**



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/viggle/viggle-remake.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/viggle/viggle-remake)

[Vidu Q4 Preview](https://docs.comfy.org/es/tutorials/partner-nodes/vidu/vidu-q4-preview)[HappyWan](https://docs.comfy.org/es/tutorials/partner-nodes/wan/happywan)
