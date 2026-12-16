---
url: https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-fabric-2/
title: VEED Fabric 2.0 en ComfyUI: foto parlante de toma larga - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:35.081937+00:00
---

# VEED Fabric 2.0 en ComfyUI: foto parlante de toma larga - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-fabric-2/

## En esta página

Volver arriba

  * Fabric 2.0: Talking Photo
  * Qué debes saber
  * Controles del nodo
  * Empezar



VEED

# VEED Fabric 2.0 en ComfyUI: foto parlante de toma larga

Copiar páginaCopiar página

Anima un retrato con VEED Fabric 2.0 en ComfyUI: hasta 5 minutos de habla con labios sincronizados desde una foto y una pista de audio, en 720p, 1080p o 2k.

Copiar páginaCopiar página

VEED Fabric 2.0 convierte una foto fija y una pista de voz en un video con habla y sincronización labial. Está diseñado para tomas largas: el clip dura lo mismo que el audio, hasta 5 minutos. Es un nodo de API en la nube: necesita una cuenta de Comfy con créditos y no descarga ningún archivo de modelo en local. Para Fabric 1.0, la sincronización labial y la eliminación de fondo, consulta [Nodos de video de VEED](https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-video).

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

## Fabric 2.0: Talking Photo

La plantilla combina un retrato de frente con una pista de narración y guarda el clip finalizado en un archivo de video.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar el JSON o buscar “VEED Fabric 2.0: Talking Photo” en la biblioteca de plantillas

**Materiales de entrada**

## sea_captain_portrait.png

Cárgalo en el nodo `LoadImage`. Un rostro claramente visible y de frente

## sea_captain_narration.flac

Cárgalo en el nodo `LoadAudio`. El habla define el movimiento de los labios y la duración del clip

## Qué debes saber

  * **La duración sigue al audio** : el habla dura de 1 a 300 segundos y el video dura exactamente lo mismo. Divide las narraciones más largas en clips.
  * **Un rostro por ejecución** : usa un retrato de frente con la boca despejada. El clip sale en 16:9, 9:16, 1:1 o cerca de 3:2 o 2:3, y cualquier otra forma se recorta a la más cercana de estas.
  * **Sin prompt** : la foto y el audio definen la actuación. Para dirigir gestos, usa [Fabric H3](https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-fabric-h3) con una toma de menos de 14 segundos.
  * **Resolución** : `720p`, `1080p` (predeterminado) o `2k`. La plantilla se abre en `720p`; cámbiala en el nodo cuando quieras `1080p` o `2k`. El nodo cobra por segundo, así que la tarifa sube con la resolución.
  * **Semilla** : cambia el valor para ejecutar el nodo de nuevo. Con las entradas sin cambios, la misma semilla puede reutilizar el video en caché; cuando el nodo se ejecuta, el resultado no es determinista sin importar la semilla.



## Controles del nodo

Control| Valores| Efecto  
---|---|---  
`image`| imagen| El rostro que habla, recortado a la forma de salida más cercana  
`audio`| pista| El habla a la que sincronizar, de 1 a 300 segundos. Define la duración del clip  
`resolution`| `720p`, `1080p`, `2k`| Resolución de salida. El nodo usa `1080p` de forma predeterminada; la plantilla comienza en `720p`  
`seed`| entero| Solo sirve como control para volver a ejecutar  
  
## Empezar

  1. Actualiza ComfyUI a una compilación nocturna posterior a 0.49.1: el nodo VEED Fabric 2.0 no está en 0.49.1 ni en compilaciones anteriores. En Desktop, establece el canal de actualización en **Latest on GitHub**
  2. Ve a Template Library y busca `VEED Fabric 2.0`
  3. Carga un retrato y una pista de voz en los nodos `LoadImage` y `LoadAudio`, elige una `resolution` y luego haz clic en **Queue**



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/veed/veed-fabric-2.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/veed/veed-fabric-2)

[Astra 2](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/astra-2)[Fabric H3](https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-fabric-h3)
