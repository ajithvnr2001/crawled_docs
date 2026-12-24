---
url: https://docs.comfy.org/es/tutorials/image/netayume/netayume-lumina/
title: NetaYume Lumina en ComfyUI: texto a imagen de anime - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:45.171873+00:00
---

# NetaYume Lumina en ComfyUI: texto a imagen de anime - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/image/netayume/netayume-lumina/

## En esta página

Volver arriba

  * Flujo de trabajo de texto a imagen de NetaYume Lumina
    * NetaYume Lumina texto a imagen
  * Descargas de modelos



NetaYume

# NetaYume Lumina en ComfyUI: texto a imagen de anime

Copiar páginaCopiar página

Ejecuta NetaYume Lumina en ComfyUI: modelo de texto a imagen de anime con Apache 2.0, ajustado desde Neta Lumina con etiquetas Danbooru en un checkpoint.

Copiar páginaCopiar página

**NetaYume Lumina** es un modelo abierto de texto a imagen para imágenes de estilo anime. Es un ajuste fino de la comunidad de [Neta Lumina](https://huggingface.co/neta-art/Neta-Lumina), construido sobre [Lumina-Image-2.0](https://huggingface.co/Alpha-VLLM/Lumina-Image-2.0) y ajustado con arte etiquetado de Danbooru, por lo que los prompts pueden nombrar personajes y artistas directamente. El modelo se distribuye como un único checkpoint todo en uno: el backbone de imagen, el codificador de texto Gemma-2-2B y el VAE de FLUX se cargan desde un solo archivo. **Aspectos destacados del modelo:**

  * Contornos nítidos, colores vibrantes y sombreado suave para personajes y escenas de anime
  * Prompts con etiquetas de Danbooru, con etiquetas `@name` para estilos de artistas como `@comfyanonymous`
  * Accesorios, texturas de ropa, peinados y fondos más definidos en personajes detallados
  * Un solo archivo de checkpoint cubre todo el pipeline, sin necesidad de descargar un codificador de texto o un VAE por separado
  * Mejor resultado a 1024x1024; los tamaños más grandes, como 1024x1536, también funcionan

**Licencia** : [Apache 2.0](https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0) **De dónde provienen los pesos** : el ajuste fino está publicado en Hugging Face como [duongve/NetaYume-Lumina-Image-2.0](https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0), y la plantilla carga su checkpoint `NetaYumev35_pretrained_all_in_one.safetensors`. La plantilla usa un subgrafo, que requiere la versión 1.24.3 o posterior del frontend de ComfyUI. Usa ComfyUI 0.3.51 o una versión posterior, que incluye el frontend 1.25.9.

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

## Flujo de trabajo de texto a imagen de NetaYume Lumina

### NetaYume Lumina texto a imagen

Genera una imagen de estilo anime a partir de un prompt con etiquetas de Danbooru. El flujo de trabajo se ejecuta como un subgrafo que expone el prompt, el tamaño del lienzo, la semilla y el checkpoint. La plantilla añade el prefijo `You are an assistant designed to generate high quality anime images based on textual prompts. <Prompt Start> ` automáticamente mediante un nodo System prompt interno, así que escribe solo tu descripción y etiquetas en el campo Prompt. ![Vista previa del flujo de trabajo de texto a imagen de NetaYume Lumina](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_netayume_lumina_t2i-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “NetaYume Lumina Text to Image” en la biblioteca de plantillas

**Salida de ejemplo** ![Salida de ejemplo de NetaYume Lumina](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_netayume_lumina_t2i.png)

## Descargas de modelos

## Checkpoint: NetaYumev35_pretrained_all_in_one.safetensors

Colócalo en `ComfyUI/models/checkpoints/`

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/image/netayume/netayume-lumina.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/image/netayume/netayume-lumina)

[NewBie-image-Exp0.1](https://docs.comfy.org/es/tutorials/image/newbie-image/newbie-image-exp-0-1)[ERNIE-Image](https://docs.comfy.org/es/tutorials/image/ernie-image/ernie-image)
