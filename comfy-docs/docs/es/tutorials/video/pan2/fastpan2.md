---
url: https://docs.comfy.org/es/tutorials/video/pan2/fastpan2/
title: FastPAN2 en ComfyUI: generaci\u00f3n de video con modelo del mundo a partir de una escena y una acci\u00f3n - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:59.635530+00:00
---

# FastPAN2 en ComfyUI: generación de video con modelo del mundo a partir de una escena y una acción - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/video/pan2/fastpan2/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * Flujo de trabajo del modelo de mundo FastPAN2
  * Descargas del modelo FastPAN2
  * Empezar



PAN2

# FastPAN2 en ComfyUI: generación de video con modelo del mundo a partir de una escena y una acción

Copiar páginaCopiar página

Ejecuta PAN 2, el modelo del mundo de IFM en MBZUAI, en ComfyUI. Dale un fotograma inicial y una descripción de la acción, y genera el video de la escena.

Copiar páginaCopiar página

PAN 2 es un modelo del mundo, no solo un generador de video: simula cómo cambia una escena en respuesta a una acción. Dale un fotograma inicial y describe lo que sucede a continuación, y hace avanzar la escena como video. Proviene del Institute of Foundation Models en MBZUAI.

## Aspectos destacados del modelo

  * **Acción, no estilo** : el prompt describe lo que ocurre a lo largo del tiempo (qué se mueve, hacia dónde viaja la cámara, qué entra en el encuadre) y el modelo renderiza el resultado
  * **Simulaciones largas en una sola ejecución** : hasta 20 segundos por ejecución, a 24 fotogramas por segundo
  * **Un redactor de descripciones hace el razonamiento** : primero, un modelo de lenguaje grande escribe el siguiente estado del mundo como una descripción con marcas de tiempo, con eventos, acciones ligadas a actores y movimiento de cámara. Después, el modelo de video renderiza el detalle que esa descripción deja abierto
  * **Empieza desde una imagen o desde texto** : ejecútalo desde un fotograma, u omite la imagen y usa solo texto
  * **Útil más allá del video** : el mismo bucle permite que un agente imagine el resultado de un plan antes de actuar sobre él
  * **Se ejecuta localmente** : el redactor de descripciones puede correr en tu propia GPU o sustituirse por un nodo de LLM socio

**Licencia** : Apache 2.0, por lo que se permite el uso comercial. **De dónde vienen los pesos** : [IFM/PAN2](https://huggingface.co/IFM/PAN2) es el repositorio oficial. ComfyUI carga los archivos reempaquetados de [Comfy-Org/PAN2](https://huggingface.co/Comfy-Org/PAN2). El método que hay detrás se describe en [arXiv 2611.38268](https://arxiv.org/abs/2611.38268). La plantilla ejecuta `fastpan2_int8_convrot.safetensors` y hace la reescritura de descripciones localmente con Qwen3.8-27B. Su latente es 1248x800, así que la plantilla renderiza en horizontal a 24 fotogramas por segundo, mientras que la salida de referencia original es vertical.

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

## Flujo de trabajo del modelo de mundo FastPAN2

Dale un fotograma inicial y describe la acción, y renderiza cómo continúa la escena. Omite el nodo `Load Image` con `Ctrl+B` y la misma plantilla se convierte en texto a video.

## Descargar flujo de trabajo

Descarga el JSON o busca “FastPAN2: World Model” en la Biblioteca de plantillas

## Imagen de entrada: architectural_rendering_modern.png

El fotograma inicial, o usa el tuyo. Abrir la plantilla desde la Biblioteca de plantillas la carga por ti; si importas el JSON descargado, descarga el archivo y selecciónalo en el nodo Load Image.

**Duración** : un solo valor de duración define la longitud del clip, 5 segundos por defecto. El número de fotogramas se calcula a partir de ese valor como `4 * ceil(seconds * 24 / 4) + 1` a 24 fps, así que basta con cambiar ese único número para que el clip sea más largo o más corto. La versión original de PAN 2 admite hasta 20 segundos. **Describe una acción, no una imagen.** El reescritor quiere una escena que se pueda seguir en el tiempo: qué se mueve, hacia dónde viaja la cámara, qué entra en el encuadre y qué debe quedarse quieto. Un sujeto y dos o tres acciones se leen mejor que una petición recargada. **Muestreo** : 8 pasos con CFG 1 y los muestreadores `euler` y `simple`. La atención dispersa está activada y conserva el 10 por ciento de los tokens con `vsa`, que es lo que permite que una ejecución a esta resolución quepa en memoria. **Si la descripción generada vuelve vacía** , el video se renderiza como ruido. Prueba primero con otra semilla, luego sube el `max_length` del reescritor de 8192 a 12288 y después acorta la petición a un sujeto, un par de acciones y 10 segundos o menos. El Qwen3.8-27B local es el eslabón débil aquí: un nodo LLM socio (ChatGPT, Claude, Gemini u OpenRouter) puede reemplazarlo, con la misma petición y la misma política.

## Descargas del modelo FastPAN2

## Diffusion: fastpan2_int8_convrot.safetensors

Modelo base de diffusion en int8. Colócalo en `ComfyUI/models/diffusion_models/`

## Text encoder: qwen3.5_9b_int8_convrot.safetensors

Codificador de texto Qwen3.5-9B congelado, 9.1 GB. Colócalo en `ComfyUI/models/text_encoders/`

## Caption LLM: qwen3.8_27b_w4a8.safetensors

Ejecuta el reescritor de prompt localmente, 16.1 GB. Colócalo en `ComfyUI/models/text_encoders/`

## VAE: wan2.2_vae.safetensors

VAE de Wan 2.2, 1.3 GB. Colócalo en `ComfyUI/models/vae/`

El repositorio [Comfy-Org/PAN2](https://huggingface.co/Comfy-Org/PAN2) también incluye los modelos base estándar en bf16 e int8, `pan2_bf16.safetensors` y `pan2_int8_convrot.safetensors`. Las configuraciones del sampler anteriores están ajustadas para el checkpoint fast; espera tener que aumentar el número de pasos cuando cargues uno estándar.

## Empezar

  1. Actualiza ComfyUI a la versión 0.48.0 o posterior, o usa la última versión de [Comfy Desktop](https://www.comfy.org/download)
  2. En Template Library, busca `FastPAN2`
  3. Carga el flujo de trabajo y descarga los cuatro archivos de modelo además de la imagen de ejemplo
  4. Describe la acción en el nodo de texto multilínea y luego ejecuta el flujo
  5. Para texto a video, selecciona `Load Image` y presiona `Ctrl+B` para omitirlo



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/video/pan2/fastpan2.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/video/pan2/fastpan2)

[Cosmos-Predict2](https://docs.comfy.org/es/tutorials/video/cosmos/cosmos-predict2-video2world)[Kandinsky 5.0](https://docs.comfy.org/es/tutorials/video/kandinsky/kandinsky-5)
