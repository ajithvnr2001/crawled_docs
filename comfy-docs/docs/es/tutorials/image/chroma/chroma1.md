---
url: https://docs.comfy.org/es/tutorials/image/chroma/chroma1/
title: Chroma1-HD y Chroma1 Radiance en ComfyUI: texto a imagen abierto basado en FLUX - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:23.376185+00:00
---

# Chroma1-HD y Chroma1 Radiance en ComfyUI: texto a imagen abierto basado en FLUX - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/image/chroma/chroma1/

## En esta página

Volver arriba

  * Texto a imagen con Chroma1-HD
  * Chroma1 Radiance texto a imagen
  * Descargas de modelos



Chroma1

# Chroma1-HD y Chroma1 Radiance en ComfyUI: texto a imagen abierto basado en FLUX

Copiar páginaCopiar página

Ejecuta las plantillas de texto a imagen Chroma1-HD y Chroma1 Radiance en ComfyUI: qué es cada modelo, qué archivos necesita y dónde colocarlos.

Copiar páginaCopiar página

Chroma1 es una familia de modelos de texto a imagen de pesos abiertos publicada bajo la licencia Apache 2.0. Ambos modelos se basan en la arquitectura FLUX.1 y comparten un mismo codificador de texto T5-XXL, así que descargas el codificador una sola vez y lo reutilizas en ambas plantillas.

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

## Texto a imagen con Chroma1-HD

Chroma1-HD es un modelo de 8.9B parámetros basado en FLUX.1-schnell, publicado como checkpoint base para finetuning en lugar de un estilo terminado. ![Vista previa del flujo de trabajo de texto a imagen con Chroma1-HD](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma_text_to_image-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Chroma: Text to Image” en la biblioteca de plantillas

Escribe un prompt y ejecútalo. La plantilla genera a 1024x1024 y acepta un prompt negativo, que puedes editar sin tocar el resto del gráfico.

## Chroma1 Radiance texto a imagen

Chroma1 Radiance genera en el espacio de píxeles en lugar de en latent comprimidos, así que decodifica sin un archivo VAE. Es experimental: el checkpoint publicado todavía se está entrenando, así que espera artefactos de detalle que las versiones posteriores deberían eliminar. ![Vista previa del flujo de trabajo de texto a imagen de Chroma1 Radiance](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma1_radiance_text_to_image-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Chroma1 Radiance Text to Image” en la Biblioteca de plantillas

El flujo de trabajo es un único subgrafo. Ábrelo para acceder al prompt, al tamaño de salida y al número de pasos del scheduler.

## Descargas de modelos

**Chroma1-HD**

## Modelo de difusión: Chroma1-HD-fp8mixed

Colócalo en `ComfyUI/models/diffusion_models/`

## VAE: ae.safetensors

Colócalo en `ComfyUI/models/vae/`

**Chroma1 Radiance**

## Modelo de difusión: chroma-radiance-x0

Colócalo en `ComfyUI/models/diffusion_models/`

**Codificador de texto para ambas plantillas**

## Codificador de texto: t5xxl_fp8_e4m3fn_scaled

Colócalo en `ComfyUI/models/text_encoders/`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/image/chroma/chroma1.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/image/chroma/chroma1)

[Ming Image 0.2](https://docs.comfy.org/es/tutorials/image/ming-image/ming-image-0-1-design)[Cosmos-Predict2](https://docs.comfy.org/es/tutorials/image/cosmos/cosmos-predict2-t2i)
