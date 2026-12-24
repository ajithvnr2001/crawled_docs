---
url: https://docs.comfy.org/es/tutorials/partner-nodes/pika/pika-soundtrack/
title: Pika Soundtrack en ComfyUI: bandas sonoras con IA para un video de 10 minutos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:46.118920+00:00
---

# Pika Soundtrack en ComfyUI: bandas sonoras con IA para un video de 10 minutos - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/pika/pika-soundtrack/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * Pika: De video a banda sonora
  * Empezar
  * Otros nodos de audio de Pika



Pika

# Pika Soundtrack en ComfyUI: bandas sonoras con IA para un video de 10 minutos

Copiar páginaCopiar página

Reemplaza el audio de un video de hasta 10 minutos con Pika Soundtrack en ComfyUI: describe ambiente, efectos y música, o déjalo vacío y Pika lee la imagen.

Copiar páginaCopiar página

**Pika Soundtrack** añade a un clip silencioso una banda sonora sincronizada con lo que ocurre en pantalla. La imagen y su duración se conservan y toda la pista de audio se reemplaza, así que cualquier diálogo del clip original desaparece. Es un nodo de API en la nube: necesita una cuenta de Comfy con créditos y no descarga archivos de modelo en local.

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

  * **Sonido que sigue a la imagen** : el modelo lee los fotogramas, así que los pasos coinciden con los escalones y el aleteo con el pájaro
  * **Varias capas en una sola instrucción** : pide ambiente, efectos puntuales y música en el mismo prompt y llegarán mezclados
  * **Funciona sin prompt** : deja `instruction` vacío y el nodo deriva el audio solo de la imagen
  * **Clips de hasta 10 minutos** : una ejecución cubre una escena completa en lugar de unos pocos segundos
  * **La duración se conserva** : la salida dura exactamente lo mismo que el clip de entrada



## Pika: De video a banda sonora

Dale a una escena silenciosa de un barco de papel una banda sonora de agua ondulante, alas aleteando y un suave campanilleo. La plantilla parte de un clip silencioso y reemplaza la pista de audio.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Pika: Video to Soundtrack” en Template Library

**Materiales de entrada**

## paper_boat_firefly.mp4

Cárgalo en `LoadVideo`. El clip silencioso sobre el que se construye la banda sonora

Abrir la plantilla desde Template Library carga el archivo por ti. Si en su lugar importas el JSON descargado, descarga `paper_boat_firefly.mp4` y selecciónalo en `LoadVideo`. **Redactar la instrucción** Describe los sonidos por capas: el fondo que recorre el clip, los eventos que coinciden con algo en pantalla y la música de fondo. Las indicaciones de sincronización funcionan, así que «un campanilleo cuando la luciérnaga se posa» coloca la campana en el fotograma en que se posa. Indica también lo que no quieres, por ejemplo «sin voces ni truenos», porque el nodo reemplaza toda la pista y el modelo rellena cualquier hueco del que no se le haya avisado. Si solo quieres ambiente, pide únicamente lluvia y agua y deja fuera la música. Para obtener una mezcla diferente del mismo clip, conserva la semilla y reescribe una capa de la instrucción. **Puntos a tener en cuenta**

  * **Se reemplaza toda la pista** : el diálogo, la música y el sonido ambiente de la fuente se eliminan
  * **Límite de duración** : el clip puede durar hasta 10 minutos
  * **Longitud de la instrucción** : hasta 10,000 caracteres
  * **Semilla** : la plantilla la fija en 42. Cámbiala para probar otra toma de la misma instrucción
  * **Salida** : el video guardado conserva la imagen y su duración, con el nuevo audio integrado en el archivo



## Empezar

  1. Actualiza ComfyUI a 0.45.0 o posterior, que incluye el nodo Pika Soundtrack
  2. Ve a Template Library y busca `Pika`
  3. Carga tu clip, describe el sonido por capas y luego haz clic en **Queue**



## Otros nodos de audio de Pika

**Pika SFX** genera un efecto de sonido a partir de una descripción, de 1 a 20 segundos de duración, y **Pika Music** crea una canción a partir de un prompt de estilo y letra opcional, de 10 a 360 segundos, o hace una versión de una canción fuente con su propia duración. Para esos dos, consulta [Pika Music y Pika SFX](https://docs.comfy.org/es/tutorials/partner-nodes/pika/pika-audio). Para los modelos de video de Pika, incluido el nodo flex que genera imagen y sonido juntos, consulta [Pika H3 Flex](https://docs.comfy.org/es/tutorials/partner-nodes/pika/pika-h3-flex). Todos los nodos de audio de Pika se ejecutan en la misma API y se facturan por cada segundo de audio generado. Consulta [Precios de nodos de socios](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para conocer la tarifa actual.

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/pika/pika-soundtrack.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/pika/pika-soundtrack)

[Moonvalley Marey](https://docs.comfy.org/es/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)[Pika H3 Flex](https://docs.comfy.org/es/tutorials/partner-nodes/pika/pika-h3-flex)
