---
url: https://docs.comfy.org/es/tutorials/partner-nodes/moss/moss-image/
title: MOSS Image en ComfyUI: texto a imagen y dise\u00f1o a imagen hasta 2K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:45.832225+00:00
---

# MOSS Image en ComfyUI: texto a imagen y diseño a imagen hasta 2K - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/moss/moss-image/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * MOSS Image: Texto a imagen (API)
  * MOSS Image: de maquetación a imagen (API)
  * Configuraciones
  * Empezar
  * Otras páginas de MOSS Image



MOSS

# MOSS Image en ComfyUI: texto a imagen y diseño a imagen hasta 2K

Copiar páginaCopiar página

Genera imágenes con el nodo socio MOSS Image en ComfyUI desde un prompt, o un prompt con cuadros de diseño que ubican cada objeto y cada texto, en 1K o 2K.

Copiar páginaCopiar página

**MOSS Image** genera una imagen a partir de un prompt y, de forma opcional, a partir de recuadros de diseño que indican dónde va cada objeto y cada línea de texto. Funciona como un nodo de socio con dos plantillas: una solo para el prompt y otra que también acepta recuadros. El nodo llama a MOSS Image en los servidores de Comfy, por lo que no se descarga nada ni se usa una GPU local. Cada renderizado consume créditos de Comfy. Esta página cubre el nodo de API. Para el modelo de pesos abiertos que se ejecuta localmente con sus propios checkpoints, consulta [MOSS-Image](https://docs.comfy.org/es/tutorials/image/moss-image/moss-image).

Para usar los Nodos asociados, debes asegurarte de haber iniciado sesión correctamente y de estar utilizando un entorno de red permitido. Consulta la sección [Descripción general de los Nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/overview) de la documentación para conocer los requisitos específicos de uso de los Nodos asociados.

## Aspectos destacados del modelo

  * **Texto que se renderiza** : una caja marcada como texto contiene los caracteres que se deben dibujar, y el checkpoint SFT renderiza las letras de forma más fiable
  * **Cajas de diseño** : dibuja una caja por elemento, etiqueta cada una y el modelo construye la escena a partir de las cajas más un prompt de escena
  * **Dos checkpoints** : `MOSS-Image-SFT-1.0` (predeterminado) compone las escenas de forma más limpia, `MOSS-Image-Base-1.0` tiene un aspecto propio
  * **Once relaciones de aspecto** : de `21:9` a `9:21`, incluida la cuadrada, en 1K o 2K
  * **Mejora opcional del prompt** : los prompts cortos se pueden ampliar antes de la generación, y la opción se omite y no se cobra cuando hay cajas conectadas
  * **Orientación y pasos ajustables** : la escala de orientación va de 1 a 10 y los pasos van de 1 a 100, ambos en la configuración avanzada



## MOSS Image: Texto a imagen (API)

Crea un retrato de moda con luz direccional y un contraste de color audaz. La plantilla envía un prompt largo a 1:1 y 2K con el checkpoint SFT. ![Vista previa del flujo de trabajo de texto a imagen de MOSS Image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_t2i-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “MOSS Image: Texto a imagen (API)” en la biblioteca de plantillas

Esta plantilla no recibe archivos de entrada. Describe la imagen finalizada en lugar de hacer una petición: el modelo se entrenó con descripciones, así que la iluminación, la lente, el material y la composición deben ir en el prompt. Coloca lo que no quieres en el prompt negativo, que no tiene efecto con una escala de orientación de 1.

## MOSS Image: de maquetación a imagen (API)

Diseña un póster de perfume con cajas separadas para el nombre de la marca, la botella de vidrio y un collage floral. La plantilla incluye un lienzo cuadrado con tres cajas ya dibujadas. ![Vista previa del flujo de trabajo de MOSS Image: de maquetación a imagen](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_layout-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “MOSS Image: Layout to Image (API)” en la Biblioteca de plantillas

**Dibujar las cajas** Abre **Crear Cajas Delimitadoras** con Nodos 2.0 para editar las cajas. Cada caja tiene un tipo, `text` o `object`, una descripción que indica qué contiene y, en el caso de una caja de texto, los caracteres que se deben mostrar. Las posiciones son relativas al lienzo, así que dale al lienzo la relación de aspecto de la imagen que quieres y mantén sincronizada con ella la relación de aspecto del nodo. El prompt y las cajas juntos funcionan mejor por debajo de 10,000 caracteres. El prompt describe toda la escena y su estilo, mientras que las cajas colocan las piezas individuales; MOSS construye la maquetación a partir de ambos. Con las cajas conectadas, el nodo ignora `prompt_enhance`, por lo que la maquetación llega al modelo sin cambios. Si no conectas nada a la entrada de cajas, el nodo se comporta como la plantilla de texto a imagen.

## Configuraciones

Configuración| Valores| Notas  
---|---|---  
`model`| `MOSS-Image-SFT-1.0` (predeterminado), `MOSS-Image-Base-1.0`| SFT renderiza el texto con más fiabilidad y compone las escenas con más limpieza  
`resolution`| `1K` (predeterminado), `2K`| El cuadrado de 1K es 1024x1024 y el de 2K es 1440x1440. Ambas plantillas incluyen 2K  
`aspect_ratio`| `21:9`, `2:1`, `16:9`, `3:2`, `4:3`, `1:1`, `3:4`, `2:3`, `9:16`, `1:2`, `9:21`| Ambas plantillas incluyen `1:1`  
`guidance_scale`| 1.0 a 10.0, predeterminado 3.0| El rango recomendado es de 3 a 6, mayor para prompts cortos  
`steps`| 1 a 100, predeterminado 50| Se recomienda al menos 50  
`prompt_enhance`| desactivado de forma predeterminada| Reescribe prompts cortos con más detalle. No se usa ni se cobra mientras las cajas estén conectadas  
`watermark`| desactivado de forma predeterminada| Añade una marca de agua generada por IA a la imagen  
  
`seed` fija un render mientras el prompt se mantiene tal como está escrito y `prompt_enhance` permanece desactivado. Con la mejora activada, la reescritura puede cambiar el resultado incluso con una semilla fija.

## Empezar

  1. Actualiza ComfyUI a 0.49.4 o posterior: este nodo incluye el nodo socio MOSS Image
  2. Ve a Template Library y busca `MOSS Image`
  3. Escribe el prompt o dibuja los cuadros y luego haz clic en **Queue**



## Otras páginas de MOSS Image

  * [MOSS-Image](https://docs.comfy.org/es/tutorials/image/moss-image/moss-image): el modelo de pesos abiertos, con Texto a imagen, edición de imagen, cajas de diseño y control de profundidad usando checkpoints locales
  * [Precios de los nodos de socios](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para conocer los créditos actuales



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/moss/moss-image.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/moss/moss-image)

[MiniMax H3 Image](https://docs.comfy.org/es/tutorials/partner-nodes/minimax/minimax-h3-image)[GPT Image 2.6](https://docs.comfy.org/es/tutorials/partner-nodes/openai/gpt-image-2-6)
