---
url: https://docs.comfy.org/es/built-in-nodes/ImageCropToMask/
title: Recortar imagen a m\u00e1scara - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:27.961533+00:00
---

# Recortar imagen a máscara - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/ImageCropToMask/

Transformación

# Recortar imagen a máscara - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Recorta una imagen al cuadro delimitador de su máscara, produciendo un sujeto centrado sobre un color de fondo sólido.

Copiar páginaCopiar página

Recorta una imagen al cuadro delimitador de su máscara, produciendo un sujeto centrado sobre un color de fondo sólido. El nodo compone la imagen enmascarada sobre el fondo elegido y redimensiona el resultado a las dimensiones de salida especificadas, lo que lo hace adecuado para flujos de trabajo 3D que esperan un sujeto centrado y sin fondo a una resolución fija.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`imágenes`| La imagen de entrada o lote de imágenes que se va a recortar.| IMAGE| Sí| —  
`máscaras`| La máscara o lote de máscaras que define el área del sujeto. Una sola máscara se aplica a todas las imágenes; de lo contrario, el tamaño del lote de máscaras debe coincidir con el tamaño del lote de imágenes. Si la resolución de la máscara difiere de la resolución de la imagen, la máscara se redimensiona automáticamente para coincidir.| MASK| Sí| —  
`ancho`| Ancho de salida en píxeles. (predeterminado: 1024)| INT| Sí| 64 a 4096 (paso 8)  
`alto`| Altura de salida en píxeles. (predeterminado: 1024)| INT| Sí| 64 a 4096 (paso 8)  
`pad_factor`| Margen adicional alrededor del cuadro delimitador de la máscara como multiplicador. (predeterminado: 1.0)| FLOAT| Sí| 1.0 a 2.0 (paso 0.01)  
`grow_mask`| Amplía o reduce la máscara en esta cantidad de píxeles antes de recortar. Los valores positivos expanden la máscara; los negativos la reducen. (predeterminado: 0)| INT| Sí| -32 a 32 (paso 1)  
`fondo`| Color de fondo detrás del sujeto enmascarado. (predeterminado: #000000)| COLOR| Sí| —  
  
Nota: La región de recorte está centrada en el cuadro delimitador de la máscara y su relación de aspecto coincide con `width` / `height`. El nodo detecta y corrige automáticamente una máscara invertida (píxeles de primer plano en el borde, fondo en el centro). Si la máscara no contiene píxeles de primer plano, el nodo prueba con la máscara invertida; si también está vacía, registra una advertencia y recorta toda la imagen. Se produce un error cuando el tamaño del lote de máscaras no coincide con el tamaño del lote de imágenes y no es una sola máscara.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`imágenes`| Las imágenes compuestas recortadas (sujeto enmascarado sobre el color de fondo elegido), redimensionadas a `width` x `height`. El tamaño del lote coincide con el lote de imágenes de entrada.| IMAGE  
`masks`| La máscara recortada del sujeto, redimensionada a `width` x `height` y alineada con las imágenes de salida. El tamaño del lote coincide con el lote de imágenes de entrada.| MASK  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageCropToMask/es.md)

* * *

**Source fingerprint (SHA-256):** `8cc34a2cbea327f1e4037f8b5cb6473c36083307b732211da6e66e1dd28c3be9`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/ImageCropToMask.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/ImageCropToMask)

[Recorte de imagen (obsoleto)](https://docs.comfy.org/es/built-in-nodes/ImageCrop)[Recorte de imagen](https://docs.comfy.org/es/built-in-nodes/ImageCropV2)
