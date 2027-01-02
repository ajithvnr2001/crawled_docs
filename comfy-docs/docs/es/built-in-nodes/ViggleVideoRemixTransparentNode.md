---
url: https://docs.comfy.org/es/built-in-nodes/ViggleVideoRemixTransparentNode/
title: Viggle Video Remix (Transparente) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.875557+00:00
---

# Viggle Video Remix (Transparente) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/ViggleVideoRemixTransparentNode/

Viggle

# Viggle Video Remix (Transparente) - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Viggle Video Remix (Transparent) reemplaza a la persona principal de un video por un personaje de una imagen usando Viggle

Copiar páginaCopiar página

El nodo Viggle Video Remix (Transparent) reemplaza a la persona principal de un video por un personaje de una imagen usando Viggle, y devuelve los fotogramas junto con una máscara del personaje. Use Join Image with Alpha y Save WEBM para escribir un video transparente: elija el códec vp9 (av1 descarta el canal alfa) y ajuste fps a 25 (el valor predeterminado es 24). El costo escala con la duración de salida.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`imagen`| El personaje que reemplaza a la persona principal en el video. Una imagen.| IMAGE| Sí| N/A  
`video`| La fuente de movimiento. Solo se reemplaza a la persona principal (frontal, central); las demás permanecen. 0.5-60 s, hasta 100 MB.| VIDEO| Sí| 0.5 a 60 segundos  
`modelo`| V4 mantiene las proporciones y los detalles del personaje; V3 adelgaza el personaje hacia proporciones humanas (predeterminado: `"V4"`).| COMBO| Sí| `"V3"`  
`"V4"`  
`semilla`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
**Nota:** La entrada de imagen debe contener exactamente una imagen; se rechaza un lote. El video se convierte a MP4 (H.264) antes de la carga, las dimensiones impares se recortan a pares y se rechaza un video de más de 100 MB.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`imágenes`| Fotogramas a 25 fps. Ajuste fps de Save WEBM a 25; el valor predeterminado es 24.| IMAGE  
`máscara`| 1 donde está el fondo. Use Join Image with Alpha y Save WEBM (solo códec vp9) para un video transparente; agregue Invert Mask antes de Image Composite Masked.| MASK  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViggleVideoRemixTransparentNode/es.md)

* * *

**Source fingerprint (SHA-256):** `cb2985704f258f2f755abc152d230da166720a155ea2d8e85704b5da55190b05`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/ViggleVideoRemixTransparentNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/ViggleVideoRemixTransparentNode)

[Viggle Video Remix](https://docs.comfy.org/es/built-in-nodes/ViggleVideoRemixNode)[Agregar prefijo de texto](https://docs.comfy.org/es/built-in-nodes/AddTextPrefix)
