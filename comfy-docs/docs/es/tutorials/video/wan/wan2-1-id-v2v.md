---
url: https://docs.comfy.org/es/tutorials/video/wan/wan2-1-id-v2v/
title: Wan 2.1 ID-V2V en ComfyUI: reestiliza un video a partir de un solo fotograma editado - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.616092+00:00
---

# Wan 2.1 ID-V2V en ComfyUI: reestiliza un video a partir de un solo fotograma editado - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/video/wan/wan2-1-id-v2v/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * Wan 2.1 ID-V2V: cambio de estilo de video
    * Descargas de modelos
    * Ejecutar el flujo de trabajo
  * Páginas relacionadas



Wan2.1

# Wan 2.1 ID-V2V en ComfyUI: reestiliza un video a partir de un solo fotograma editado

Copiar páginaCopiar página

Ejecuta Wan 2.1 ID-V2V en ComfyUI local: edita el primer fotograma y el modelo reconstruye escena, luz y estilo; las personas conservan identidad y movimiento.

Copiar páginaCopiar página

Wan 2.1 ID-V2V cambia el estilo de un video sin perder a las personas que aparecen en él. Dale un clip de origen y un fotograma editado de ese clip, y generará un video nuevo cuya escena, iluminación y estilo siguen la edición. El rostro, el cabello, la mirada y el movimiento del sujeto provienen del metraje original, no de la edición. El modelo es un checkpoint de imagen a video de Wan 2.1 con control VACE, publicado por Eyeline Labs como artefacto de investigación. Funciona con pesos abiertos en tu propia GPU, así que el clip nunca sale de la máquina. El flujo de trabajo sirve para cuando ya filmaste la actuación y ahora quieres que suceda en otro lugar.

## Aspectos destacados del modelo

  * **Cambia el estilo desde un solo cuadro** : modifica el escenario, la luz o el aspecto del primer cuadro del clip y toda la toma lo sigue
  * **La identidad y la actuación se mantienen** : el sujeto conserva el rostro, el cabello, la mirada y el movimiento del clip de origen en lugar de redibujarse
  * **El tiempo no se altera** : la salida dura lo mismo que el clip de origen y hereda su frecuencia de cuadros
  * **Dos compilaciones del modelo** : la compilación predeterminada usa como conditioning al sujeto segmentado, y una segunda versión añade normales de superficie y profundidad para una geometría más precisa
  * **Cuatro pasos por ejecución** : la plantilla empareja el modelo con un LoRA destilado, así que una muestra requiere cuatro pasos

**Licencia** : Apache 2.0. **De dónde vienen los pesos** : los checkpoints de investigación se publican en [Eyeline-Labs/ID-V2V](https://huggingface.co/Eyeline-Labs/ID-V2V). La compilación en un solo archivo que cargan estos flujos de trabajo está en [Kijai/Wan_ID_V2V_comfy](https://huggingface.co/Kijai/Wan_ID_V2V_comfy), con el codificador de texto y CLIP Vision compartidos en [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged).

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

## Wan 2.1 ID-V2V: cambio de estilo de video

Convierte un paseo costero soleado en una noche lluviosa de neón. El primer cuadro editado establece la nueva iluminación, mientras que el clip fuente aporta el movimiento del ciclista.

## Descargar flujo de trabajo

Descarga el JSON o busca “Wan 2.1 ID-V2V: Video Restyling” en Template Library

**Materiales de entrada**

## wan_coastal_rider_source.mp4

Carga este archivo en `LoadVideo`. Es el clip al que vas a cambiar el estilo y la fuente del movimiento

## wan_rider_midnight.png

Carga este archivo en `LoadImage`. Es el primer cuadro editado que establece la nueva escena

Abrir la plantilla desde Template Library carga ambos archivos automáticamente. Si, en cambio, importas el JSON descargado, descarga los dos archivos y selecciónalos en `LoadVideo` y `LoadImage`. El cuadro editado llega al gráfico dos veces: como cuadro inicial de la salida y como ancla de identidad que completa los cuadros de relleno del acondicionamiento. Mantén al sujeto en la misma postura y posición al editar, y cambia lo que lo rodea.

### Descargas de modelos

El codificador de texto y el codificador CLIP Vision provienen del reempaquetado de Comfy-Org. El modelo de difusión, el VAE y el LoRA destilado son compilaciones de un solo archivo de la misma versión.

## Modelo de difusión: wan_2.1_idv2v_int8_convrot.safetensors

Colócalo en `ComfyUI/models/diffusion_models/`. La compilación INT8 ConvRot que carga la plantilla

## Codificador de texto: umt5_xxl_fp8_e4m3fn_scaled.safetensors

Colócalo en `ComfyUI/models/text_encoders/`

## VAE: Wan2_1_VAE_bf16.safetensors

Colócalo en `ComfyUI/models/vae/`

## CLIP Vision: clip_vision_h.safetensors

Colócalo en `ComfyUI/models/clip_vision/`

## LoRA: lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors

Colócalo en `ComfyUI/models/loras/`. El LoRA de aceleración de cuatro pasos
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── wan_2.1_idv2v_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── Wan2_1_VAE_bf16.safetensors
    │   ├── 📂 clip_vision/
    │   │   └── clip_vision_h.safetensors
    │   └── 📂 loras/
    │       └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    

### Ejecutar el flujo de trabajo

  1. Actualiza ComfyUI a 0.38.0 o una versión posterior: el flujo de trabajo usa la entrada `ref_pad_image`
  2. Abre la plantilla desde Template Library, o importa el JSON y carga los dos archivos de entrada
  3. Edita el primer cuadro de tu propio clip, describe la nueva escena en el prompt positivo y luego envía el flujo de trabajo a la cola

Configura **Width** , **Height** y **Length (frames)** una sola vez: la plantilla controla ambos nodos Wan con los mismos tres valores. Usa múltiplos de 16 para las dimensiones y 4n + 1 cuadros. El clip proporciona la frecuencia de cuadros y la salida no tiene audio.

## Páginas relacionadas

  * [Wan2.1 VACE](https://docs.comfy.org/es/tutorials/video/wan/vace): el modelo de control sobre el que se basa este checkpoint
  * [Wan2.1](https://docs.comfy.org/es/tutorials/video/wan/wan-video): los flujos de trabajo de texto a video e imagen a video para el modelo base



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/video/wan/wan2-1-id-v2v.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/video/wan/wan2-1-id-v2v)

[Wan2.2 Fun Camera](https://docs.comfy.org/es/tutorials/video/wan/wan2-2-fun-camera)[Wan2.1](https://docs.comfy.org/es/tutorials/video/wan/wan-video)
