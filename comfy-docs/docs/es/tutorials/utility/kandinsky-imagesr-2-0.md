---
url: https://docs.comfy.org/es/tutorials/utility/kandinsky-imagesr-2-0/
title: Kandinsky ImageSR 2.0 en ComfyUI: ampliaci\u00f3n de im\u00e1genes con IA a 4x - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.525311+00:00
---

# Kandinsky ImageSR 2.0 en ComfyUI: ampliación de imágenes con IA a 4x - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/utility/kandinsky-imagesr-2-0/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * Aumentar imagen: Kandinsky ImageSR 2.0
    * Configuraciones y límites
    * Descargas de modelos
    * Cómo ejecutar
  * Páginas relacionadas



Upscale & Restore

# Kandinsky ImageSR 2.0 en ComfyUI: ampliación de imágenes con IA a 4x

Copiar páginaCopiar página

Amplía imágenes a 4x con Kandinsky ImageSR 2.0: upscaler de difusión de un paso que recrea textura sin prompt y usa mosaicos en salidas grandes sin agotar VRAM.

Copiar páginaCopiar página

Kandinsky ImageSR 2.0 es un upscaler de diffusion de un solo paso del equipo de Kandinsky. Aumenta la nitidez de una imagen sin prompt de texto: el modelo redimensiona la imagen al factor objetivo, predice textura fina en un solo paso de diffusion y después iguala los colores con el original. La idea es una mejora fiel en lugar de una regeneración. La fuente conserva su composición, así que la tarea consiste en recuperar el detalle que descarta un redimensionado o en inventar textura plausible de cabello, tela y follaje a 2x y 4x.

## Aspectos destacados del modelo

  * **Upscale de 1, 2 o 4** : el factor 1 mejora la imagen en su tamaño original, 2 y 4 la amplían, y una ejecución de 4x genera dieciséis veces los píxeles
  * **No hace falta prompt** : el modelo lee la imagen, así que no hay nada que describir ni nada que equivocar
  * **Un solo paso de muestreo** : un único paso Euler, y la creatividad define cuánto detalle nuevo puede añadir
  * **Los colores se mantienen** : el resultado se ajusta a la fuente, y la fuerza del ajuste es regulable cuando quieres el color propio del modelo
  * **Tiling para salidas grandes** : la imagen se divide en mosaicos superpuestos, así un upscale grande cabe en la VRAM de la que dispones

**Licencia** : MIT. **De dónde vienen los pesos** : el modelo lo publica kandinskylab en [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0), y la exportación INT8 ConvRot que carga este flujo de trabajo está en [kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot). El flujo de trabajo se ejecuta con nodos integrados de ComfyUI, sin ningún paquete de nodos personalizado. **Requisito de versión** : la plantilla necesita ComfyUI 0.50.0 o posterior.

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

## Aumentar imagen: Kandinsky ImageSR 2.0

Amplía una foto de una guacamaya azul y dorada y reconstruye el detalle de las plumas. La plantilla carga los pesos INT8 ConvRot más pequeños, y los dos paneles de **Comparar imágenes** muestran la fuente junto al resultado. ![Vista previa del flujo de trabajo de aumento de imagen de Kandinsky ImageSR 2.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_kandinsky_imagesr_2_0_upscale_image-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “Image Upscale: Kandinsky ImageSR 2.0” en la Biblioteca de plantillas

**Materiales de entrada**

## blue_gold_macaw.png

Cárgala en `LoadImage`. Cualquier imagen sirve como punto de partida

Abrir la plantilla desde la Biblioteca de plantillas carga el archivo por ti. Si en su lugar importas el JSON descargado, descarga `blue_gold_macaw.png` y selecciónalo en `LoadImage`. **Salida de ejemplo**

![Imagen de entrada](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/blue_gold_macaw.png)![Salida de ejemplo de aumento de Kandinsky ImageSR 2.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_kandinsky_imagesr_2_0_upscale_image.png)

### Configuraciones y límites

  * **Factor de aumento** : `1`, `2` o `4`. El factor 1 conserva el lienzo y solo añade detalle
  * **Creatividad** (0 a 8, valor de plantilla 4): los valores más altos inventan más textura. Bájala para texto, rostros y logotipos, y revisa el resultado en **Comparar imágenes**
  * **Activar mosaico** : desactivado en la plantilla. Reduce la memoria máxima en las salidas grandes. Empieza con mosaicos de 1024 px y una superposición de 256 px, que es un cuarto del mosaico, para suavizar las uniones
  * **Intensidad de coincidencia de color** : en `1`, el resultado coincide exactamente con la fuente. Bájala para conservar más del color propio del modelo



### Descargas de modelos

## Modelo de difusión: Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors

Colócalo en `ComfyUI/models/diffusion_models/`. La transformación INT8 ConvRot que carga la plantilla

## VAE: ae.safetensors

Colócalo en `ComfyUI/models/vae/`. El VAE FLUX.1 con el que el ampliador codifica y decodifica
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors
    │   └── 📂 vae/
    │       └── ae.safetensors
    

### Cómo ejecutar

  1. Actualiza ComfyUI a 0.50.0 o posterior
  2. Abre la plantilla desde la Biblioteca de plantillas, o importa el JSON y selecciona los dos archivos descargados
  3. Elige el factor de aumento y la creatividad, luego pon el flujo de trabajo en cola

El flujo de trabajo es un subgrafo: usa **Entrar en subgrafo** en él para acceder a los cargadores, el scheduler y las configuraciones de mosaico. El archivo guardado se escribe con el tamaño escalado.

## Páginas relacionadas

  * [Escalar imágenes](https://docs.comfy.org/es/tutorials/utility/image-upscale): los demás upscalers de imágenes en ComfyUI
  * [SeedVR2](https://docs.comfy.org/es/tutorials/utility/seedvr2): un upscaler de difusión de un solo paso para imágenes y videos
  * [Kandinsky 5](https://docs.comfy.org/es/tutorials/video/kandinsky/kandinsky-5): el modelo de video del mismo equipo



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/utility/kandinsky-imagesr-2-0.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/utility/kandinsky-imagesr-2-0)

[Ampliación de imágenes](https://docs.comfy.org/es/tutorials/utility/image-upscale)[Ampliación de video](https://docs.comfy.org/es/tutorials/utility/video-upscale)
