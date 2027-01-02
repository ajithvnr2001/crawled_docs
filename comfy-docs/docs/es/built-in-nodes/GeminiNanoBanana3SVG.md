---
url: https://docs.comfy.org/es/built-in-nodes/GeminiNanoBanana3SVG/
title: Gemini Nano Banana 3 SVG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.298862+00:00
---

# Gemini Nano Banana 3 SVG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/GeminiNanoBanana3SVG/

Gemini

# Gemini Nano Banana 3 SVG - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Gemini Nano Banana 3 SVG convierte un diseño en un SVG editable por capas

Copiar páginaCopiar página

El nodo Gemini Nano Banana 3 SVG convierte un diseño en un SVG editable por capas, edita un diseño SVG existente o crea uno nuevo a partir de un prompt de texto, utilizando el modo de capas SVG de Gemini Nano Banana 3.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`imágenes`| Diseños opcionales para convertir o imágenes de referencia, hasta 14. Ranura ampliable: conecta imágenes a `image_1` hasta `image_14`.| AUTOGROW| Sí| Hasta 14 imágenes  
`prompt`| Describe el SVG que se va a crear, o la conversión y las ediciones que se aplicarán al diseño de entrada (predeterminado: vacío, al menos 1 carácter).| STRING| Sí| Texto multilínea (al menos 1 carácter)  
`resolución`| Nitidez de las fotos incrustadas en el SVG al ampliar o imprimir. Ambas se ven igual al tamaño normal.| COMBO| Sí| `"1K"`  
`"2K"`  
`nivel de razonamiento`| Los niveles más altos añaden más detalle vectorial, pero tardan más y cuestan más (predeterminado: `"MEDIUM"`).| COMBO| Sí| `"MINIMAL"`  
`"MEDIUM"`  
`"HIGH"`  
`semilla`| El modelo ignora la semilla. Cámbiala para ejecutar el nodo de nuevo con las mismas entradas (predeterminado: 42).| INT| Sí| 0 a 18446744073709551615  
`prompt del sistema`| Instrucciones fundamentales que dictan el comportamiento de una IA (predeterminado: prompt de sistema de imágenes de Gemini integrado).| STRING| No| Texto multilínea  
  
**Nota:** El prompt debe contener al menos un carácter que no sea espacio en blanco. `system_prompt` es una entrada avanzada; cuando se deja vacía, el nodo no usa ninguna instrucción de sistema más allá de la predeterminada del modelo.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`svg`| El documento SVG por capas generado.| SVG  
`imagen`| Renderizado propio de Google del diseño final.| IMAGE  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GeminiNanoBanana3SVG/es.md)

* * *

**Source fingerprint (SHA-256):** `7e245f690130f5086b7f407f774cb5e607c4e5081af0ffaa84cf0901178d4f07`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/GeminiNanoBanana3SVG.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/GeminiNanoBanana3SVG)

[Nano Banana 2.1](https://docs.comfy.org/es/built-in-nodes/GeminiNanoBanana2V2)[Edición de imagen Grok](https://docs.comfy.org/es/built-in-nodes/GrokImageEditNode)
