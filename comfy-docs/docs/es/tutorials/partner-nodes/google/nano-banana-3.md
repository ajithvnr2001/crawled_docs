---
url: https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-3/
title: Nano Banana 3: generaci\u00f3n y edici\u00f3n de im\u00e1genes con IA y capas en ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:04.813698+00:00
---

# Nano Banana 3: generación y edición de imágenes con IA y capas en ComfyUI - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-3/

## En esta página

Volver arriba

  * Para qué sirve Nano Banana 3
  * Úsalo
  * Workflows
    * Texto a imagen
    * Edición de imagen
    * Descomposición en capas
    * Imagen a SVG
  * Ajustes importantes
  * ¿Qué modelo elegir?
  * Primeros pasos



Google

# Nano Banana 3: generación y edición de imágenes con IA y capas en ComfyUI

Copiar páginaCopiar página

Ejecuta Nano Banana 3 en ComfyUI con workflows listos: salida de 1K a 8K, alfa nativo, descomposición en capas y salida SVG editable

Copiar páginaCopiar página

Nano Banana 3 (`gemini-nano-banana-3`) está disponible en ComfyUI a través de Partner Nodes. Lo cubren dos nodos: `Nano Banana 3` genera y edita imágenes, y `Nano Banana 3 SVG` convierte un diseño en un documento SVG editable.

## Para qué sirve Nano Banana 3

  * **Generación y edición en un solo nodo** : empieza con un prompt, o conecta imágenes de referencia y describe el cambio. Acepta hasta 14 referencias por llamada.
  * **Salida de 1K a 8K** : elige un preset, o fija tamaños exactos en píxeles con `custom`, desde un icono cuadrado hasta un póster vertical.
  * **Alfa nativo** : con `background` en `transparent` el nodo devuelve una imagen RGBA real, así que recortes, stickers y logos entran directos en un compuesto.
  * **Descomposición en capas** : pide una división y una sola ejecución devuelve un fondo limpio más cada sujeto en su propia capa transparente de lienzo completo.
  * **Salida SVG editable** : el segundo nodo devuelve un documento SVG y el render del propio modelo, para trabajo de diseño que debe seguir siendo vectorial.
  * **Nivel de razonamiento ajustable** : `MINIMAL`, `MEDIUM` y `HIGH` cambian velocidad y créditos por más razonamiento antes de dibujar, y `HIGH` añade detalle vectorial en las ejecuciones SVG.



## Úsalo

Se ejecuta en la misma cuenta de Comfy y se factura con los mismos créditos que al ejecutarlo en ComfyUI aquí abajo. Consulta [Precios de Partner Nodes](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para las tarifas por modelo y [Límites de concurrencia](https://docs.comfy.org/es/tutorials/partner-nodes/concurrency-limits) para saber cuántas peticiones puedes tener en curso.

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

## Workflows

### Texto a imagen

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar workflow

Descarga el JSON o busca “Nano Banana Pro 3: Text to Image” en la Biblioteca de plantillas

Escribe la descripción de la imagen que quieres y ejecuta el workflow. No hacen falta archivos de entrada: el prompt es la única entrada y el resultado se guarda como PNG. ![Escena de estudio con una mano de juguete regordeta agarrando un plátano gigante, rodeada de accesorios 3D flotantes sobre un fondo amarillo de rayos](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_pro_3_t2i.png)

### Edición de imagen

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar workflow

Descarga el JSON o busca “Nano Banana Pro 3: Image Edit” en la Biblioteca de plantillas

**Materiales de entrada**

## Descargar imagen de ejemplo

La fotografía de la piscina que usa el workflow

El workflow usa un solo nodo de edición: `Load Image` alimenta a `Nano Banana 3` y `Image Compare` muestra el resultado junto al original. Carga tu imagen, describe el cambio y ejecuta el workflow. Para encadenar ediciones, añade otro nodo `Nano Banana 3`, conecta la salida de imagen del primero a su entrada `images` y describe allí el siguiente cambio.

![Casa de estilo mid-century con una piscina en primer plano y dos personas en la terraza](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/nano_banana_3_pool_base.jpg)![La misma escena de piscina con una gran criatura de garabato rosa detrás de la casa y dos garabatos naranjas pequeños en la terraza](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_pro_3_image_edit.png)

### Descomposición en capas

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar workflow

Descarga el JSON o busca “Layer Decomposition: Nano Banana Pro 3” en la Biblioteca de plantillas

## Descargar imagen de ejemplo

La escena de calle lluviosa que usa el workflow

Carga una imagen y pide una división en el prompt, por ejemplo “divide esta escena en un fondo, el carrito de venta, el helado, el chacal y el perro negro pequeño”. Una ejecución devuelve varias imágenes: un fondo limpio y una capa transparente de lienzo completo por sujeto. Los resultados del mismo tamaño llegan en un solo lote, así que usa `Image From Batch` para elegir una capa. El número de capas lo decide el prompt, no un widget. Pide un único sujeto y el mismo nodo lo aísla en un PNG transparente. ![Las capas que devuelve el workflow: un fondo limpio, el carrito de venta, el helado, el chacal y el perro negro pequeño, cada uno aislado en su propio lienzo transparente](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_nano_banana_pro_3_layer_split.png)

### Imagen a SVG

`Nano Banana 3 SVG` recibe una imagen y una instrucción y devuelve un documento SVG en su salida `svg` y el render del propio modelo en su salida `image`. Conecta `Save SVG` para el archivo vectorial y `Save Image` para la previsualización. Los gráficos planos se convierten en trazados reales, así que un póster, un logo o una etiqueta vuelven editables. Las fotografías dentro del diseño se mantienen como capas de imagen incrustadas de alta resolución, que es como el modelo las conserva intactas. Las ilustraciones muy densas pueden volver simplificadas, así que pide detalle vectorial denso y usa `thinking_level` en `HIGH` cuando la fidelidad importe. Las ejecuciones SVG tardan varios minutos y cuestan más que una ejecución de imagen.

## Ajustes importantes

Ajuste| Qué hace  
---|---  
`resolution`| `1K`, `2K`, `4K` u `8K`, cada uno con una relación de aspecto, o `custom` para ancho y alto exactos entre 512 y 5632 píxeles en pasos de 32, siempre que ancho × alto no supere 2048 × 2048 y la relación de aspecto no pase de 8:1. Los presets son la vía para superar ese límite de área. A más resolución, más coste por imagen  
`aspect_ratio`| Con `auto` en una edición, la salida sigue la relación de la primera imagen de referencia si está en la lista; si no, sigue el tamaño de la entrada. El resto son relaciones fijas: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`  
`background`| `auto` deja decidir al modelo, `opaque` fuerza un fondo relleno y `transparent` devuelve una imagen RGBA con transparencia real  
`thinking_level`| `MINIMAL` es el más rápido y no añade coste de razonamiento; `MEDIUM` y `HIGH` gastan más tiempo y créditos antes de dibujar  
`images`| Hasta 14 imágenes de referencia por llamada. Cada una va a una entrada numerada y se pasa al modelo en orden  
`response_modalities`| `IMAGE` devuelve la imagen. `IMAGE+TEXT` devuelve también el texto del modelo en la salida `text`  
`seed`| El modelo ignora el valor. Cámbialo para volver a ejecutar el nodo con las mismas entradas  
`system_prompt`| Instrucciones base que definen cómo responde el modelo. El valor por defecto ya le indica que siempre genere una imagen  
  
La salida en 8K produce archivos de entre 70 y 120 MB aproximadamente, tarda cerca de un minuto por imagen y una sola ejecución no puede devolver más de una imagen 8K. Mantén las plantillas y los trabajos por lotes entre 1K y 4K.

## ¿Qué modelo elegir?

Modelo| Resoluciones de salida| Niveles de razonamiento| Ideal para  
---|---|---|---  
**Nano Banana 3**|  1K, 2K, 4K, 8K, personalizado| MINIMAL, MEDIUM, HIGH| Trabajo que necesita el detalle más nítido, alfa nativo, capas o salida vectorial  
**[Nano Banana 2.1](https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-2-1)**|  1K, 2K, 4K| MINIMAL, MEDIUM, HIGH| Generación y edición diarias a menor coste  
**[Nano Banana 2](https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-2)**|  1K, 2K, 4K| MINIMAL, HIGH| Equilibrio entre calidad y velocidad en tamaños grandes  
**[Nano Banana 2 Lite](https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-2-lite)**|  1K| MINIMAL, HIGH| Borradores rápidos y baratos, y ejecuciones de gran volumen  
  
## Primeros pasos

  1. Actualiza ComfyUI a 0.47.5 o superior: los workflows usan el nodo `Nano Banana 3`
  2. Haz doble clic en el lienzo y busca “Nano Banana 3”, o abre la Biblioteca de plantillas y elige Texto a imagen, Edición de imagen o Descomposición en capas
  3. Introduce un prompt. Para editar, carga antes una imagen en el nodo `Load Image`
  4. Elige la resolución y el nivel de razonamiento, y ejecuta el workflow

La sintaxis de los prompts y el material de referencia del propio modelo están documentados en el [Nano Banana cookbook](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb#nano-banana-3) de Google.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/google/nano-banana-3.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/google/nano-banana-3)

[Nano Banana 2.1](https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-2-1)[Nano Banana Pro](https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-pro)
