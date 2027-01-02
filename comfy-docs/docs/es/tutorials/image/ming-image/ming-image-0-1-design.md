---
url: https://docs.comfy.org/es/tutorials/image/ming-image/ming-image-0-1-design/
title: Ming Image 0.2 Design: texto a imagen y edici\u00f3n de imagen en ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:24.901616+00:00
---

# Ming Image 0.2 Design: texto a imagen y edición de imagen en ComfyUI - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/image/ming-image/ming-image-0-1-design/

## En esta página

Volver arriba

  * Para qué sirve Ming Image 0.2 Design
  * Salidas de ejemplo
  * Flujo de trabajo de texto a imagen de Ming Image 0.2 Design
    * Pasos para ejecutar el flujo de trabajo
    * Descargas de modelos
    * Comparar configuraciones
  * Flujo de trabajo de edición de imágenes de Ming Image 0.2 Design
  * Guía de prompts
  * Empezar



Ming Image

# Ming Image 0.2 Design: texto a imagen y edición de imagen en ComfyUI

Copiar páginaCopiar página

Genera diseños con texto legible y fondos transparentes, o convierte una foto en un diseño, con Ming Image 0.2 Design en ComfyUI

Copiar páginaCopiar página

**Ming Image 0.2 Design** es un modelo de texto a imagen y edición de imágenes de 6B con pesos abiertos de inclusionAI (Ant Group), publicado bajo la licencia MIT. Está orientado al trabajo de diseño más que al realismo fotográfico: pantallas de interfaz, infografías, pósteres y otras composiciones que contienen mucho texto. Las salidas son RGBA con un canal alfa real, así que puedes colocar un resultado transparente directamente en un archivo de diseño. El flujo de trabajo coloca una etapa de reescritura del prompt antes del sampler. Qwen3.8-27B expande una idea breve en una descripción estructurada de la composición antes del muestreo, y el potenciador se puede desactivar cuando quieres que tu texto se envíe exactamente como lo escribiste. **Enlaces relacionados**

  * [inclusionAI/Ming-Image (GitHub)](https://github.com/inclusionAI/Ming-Image)
  * [Comfy-Org/Ming-Image (Hugging Face)](https://huggingface.co/Comfy-Org/Ming-Image)
  * [inclusionAI/Ming-Image-0.2-Design (Hugging Face)](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)



## Para qué sirve Ming Image 0.2 Design

  * **Diseños largos y estructurados** : páginas, pósteres e infografías con muchas secciones, compuestos sección por sección
  * **Representación de texto** : las cadenas entrecomilladas en el prompt se respetan con precisión, por lo que las etiquetas, los precios y los títulos se mantienen legibles
  * **Salida transparente** : imágenes RGBA con un canal alfa real para la composición de elementos aislados
  * **Edición de imágenes** : recomponer una foto o reconstruirla como una composición diseñada a partir de imágenes de referencia y cuadros delimitadores
  * **Reescritura de prompts** : un modelo de visión-lenguaje que sigue instrucciones amplía una breve indicación en una descripción detallada del diseño
  * **Pesos abiertos** : con licencia MIT, por lo que puedes usar y ajustar los checkpoints libremente



## Salidas de ejemplo

Generación de texto a imagen de un diseño con mucho texto, guardada como un solo PNG: ![Ejemplo de texto a imagen de Ming Image 0.2 Design](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_ming_image_01_design_t2i.png)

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

## Flujo de trabajo de texto a imagen de Ming Image 0.2 Design

Genera una composición de diseño a partir de un prompt de texto, mientras el modelo se encarga de la disposición, la tipografía y la transparencia del fondo. ![Vista previa del flujo de trabajo de texto a imagen de Ming Image 0.2 Design](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ming_image_01_design_t2i-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “Ming Image 0.2 Design” en la Biblioteca de plantillas

### Pasos para ejecutar el flujo de trabajo

  1. Entra en el subgrafo **Text to Image (Ming Image 0.2 Design)** con el botón **Entrar en subgrafo** en la parte inferior de ese nodo
  2. Escribe tu prompt en el campo `prompt`, describiendo la disposición sección por sección y poniendo entre comillas cualquier texto que quieras que se renderice
  3. Elige el lienzo con el nodo `ResolutionSelector`: 2048 x 2048 ofrece la mejor calidad y 1024 x 1024 es más rápido
  4. Deja activado el mejorador de prompt para que Qwen3.8-27B expanda tu prompt, o desactiva `enable_PE` para enviar tu texto exactamente como lo escribiste
  5. Pon el prompt en cola. La imagen decodificada aparece en el nodo `PreviewImage`
  6. Para obtener un fondo transparente, antepón una frase RGBA a tu prompt, por ejemplo `RGBA, 4-channel, transparent background`



### Descargas de modelos

## ming_image_0.2_design_int8_convrot.safetensors

Modelo de difusión para Ming Image 0.2 Design (cargado por la plantilla).

## ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors

Codificador de texto para Ming Image 0.2 Design (cargado por la plantilla).

## qwen3.8_27b_w4a8.safetensors

Codificador de texto de reescritura de prompts que usa el mejorador de prompt.

## ming_image_vae_bf16.safetensors

VAE para Ming Image 0.2 Design.

**Ubicación de almacenamiento de los modelos**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── ming_image_0.2_design_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors
    │   │   └── qwen3.8_27b_w4a8.safetensors
    │   └── 📂 vae/
    │       └── ming_image_vae_bf16.safetensors
    

Ese repositorio también publica una versión bf16 del modelo de difusión, [ming_image_0.2_design_bf16.safetensors](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/diffusion_models/ming_image_0.2_design_bf16.safetensors), y un codificador de texto w4a8, [ming_image_0.2_ling_mini_2.0_w4a8.safetensors](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/text_encoders/ming_image_0.2_ling_mini_2.0_w4a8.safetensors).

### Comparar configuraciones

La cuadrícula de abajo muestra el mismo prompt y la misma semilla con distintos valores de CFG y números de pasos, con el sampler y el scheduler fijos en euler y simple. La imagen enmarcada usa la configuración predeterminada de la plantilla. La plantilla no tiene ajuste de CFG, lo que equivale a CFG 1 aquí. Recorre una fila para ver qué cambia el valor de CFG, y una columna para ver qué cambia al aumentar los pasos. ![Ming Image con CFG de 1 a 10 y cuatro números de pasos, con euler y simple. La configuración predeterminada de la plantilla está enmarcada.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/ming-image.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=34e8aee810056c23bff4fa678765fcd5) La cuadrícula completa en Comfy Hub tiene todas las combinaciones de CFG, pasos, sampler y scheduler. Elige qué dos configuraciones colocar como filas y columnas, fija las otras dos y luego haz clic en una imagen para verla más grande o comparar dos lado a lado. Arrastra cualquier imagen a ComfyUI para cargar su flujo de trabajo con esa configuración.

## Abrir la cuadrícula de configuraciones completa

4400 imágenes de este flujo de trabajo en Comfy Hub, con un mismo prompt y una misma semilla.

## Flujo de trabajo de edición de imágenes de Ming Image 0.2 Design

Edita una imagen existente o recompón una foto como un diseño de maquetación. Conecta imágenes de referencia, dibuja cajas sobre ellas y el subgrafo incluido reescribe tus cajas y el JSON de diseño en la descripción que lee el modelo. ![Vista previa del flujo de trabajo de edición de imágenes de Ming Image 0.2 Design](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ming_image_01_design_image_edit-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “Ming Image 0.2 Design: Image Edit” en la Biblioteca de plantillas

## yellow_arch_daisy_field.png

Foto de ejemplo para editar. Reemplázala por tu propia imagen

Abrir la plantilla desde la Biblioteca de plantillas carga el archivo automáticamente. Si importas el JSON descargado en su lugar, descarga `yellow_arch_daisy_field.png` y selecciónala en el nodo **LoadImage**.

  * **Imágenes de referencia** : hasta ocho (`image_1` a `image_8`); solo se requiere `image_1`
  * **Tamaño de entrada** : habilita el nodo `Resize Image/Mask` (selecciónalo y pulsa `Ctrl-B`) cuando la imagen supere los 2048 x 2048
  * **Pesos** : la plantilla de edición carga el modelo diffusion, el codificador de texto y el VAE desde Descargas de modelos. El codificador de reescritura de prompts no se usa
  * **Prompt** : describe la edición en lenguaje sencillo o conserva el constructor de cajas delimitadoras y deja que escriba la descripción estilo Figma de Ming



## Guía de prompts

  * [Reescritura de prompts de texto a imagen](https://github.com/inclusionAI/Ming-Image#text-to-image-prompt-rewriting): la estructura oficial del prompt y el system prompt del reescritor que ejecuta el enhancer de este flujo de trabajo
  * [Consejo para generar con fondo transparente](https://github.com/inclusionAI/Ming-Image#transparent-background-generation-tip): las frases RGBA fijas que debes anteponer a un prompt



## Empezar

  1. Actualiza ComfyUI a la última versión. El soporte de Ming Image 0.2 está en las compilaciones más recientes de ComfyUI
  2. Ve a Biblioteca de plantillas y busca `Ming Image 0.2 Design`



Comfy Desktop y Comfy Cloud siguen las versiones estables, así que un modelo que solo tiene soporte en la compilación más reciente de ComfyUI puede que aún no esté disponible allí.

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/image/ming-image/ming-image-0-1-design.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/image/ming-image/ming-image-0-1-design)

[Mage-Flow](https://docs.comfy.org/es/tutorials/image/mage-flow/mage-flow)[Chroma1](https://docs.comfy.org/es/tutorials/image/chroma/chroma1)
