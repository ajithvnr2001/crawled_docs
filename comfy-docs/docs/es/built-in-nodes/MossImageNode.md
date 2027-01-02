---
url: https://docs.comfy.org/es/built-in-nodes/MossImageNode/
title: Imagen MOSS - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.071768+00:00
---

# Imagen MOSS - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/MossImageNode/

MOSS

# Imagen MOSS - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo MOSS Image genera una imagen a partir de un prompt de texto con la API de MOSS Image

Copiar páginaCopiar página

El nodo MOSS Image genera una imagen a partir de un prompt de texto con la API de MOSS Image, opcionalmente guiada por cuadros delimitadores que colocan objetos y texto en el diseño. Conecta cuadros desde el nodo Create Bounding Boxes para controlar dónde se colocan las cosas.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`texto descriptivo`| Qué generar. Con cuadros delimitadores, describe aquí la escena y el estilo generales. El prompt y los cuadros juntos funcionan mejor por debajo de 10,000 caracteres (predeterminado: vacío).| STRING| Sí| 1 a 32000 caracteres  
`cuadros_delimitadores`| Cuadros opcionales de Create Bounding Boxes que colocan objetos o texto en la imagen. Las posiciones son relativas al lienzo, así que proporciónale la relación de aspecto de la imagen.| ARRAY| No| N/A  
`modelo`| SFT representa el texto de forma más fiable. Base es el modelo antes del ajuste fino, con un aspecto diferente (predeterminado: `"MOSS-Image-SFT-1.0"`).| COMBO| Sí| `"MOSS-Image-SFT-1.0"`  
`"MOSS-Image-Base-1.0"`  
`proporción_de_aspecto`| Relación de aspecto de la imagen generada (predeterminado: `"1:1"`).| COMBO| Sí| `"21:9"`  
`"2:1"`  
`"16:9"`  
`"3:2"`  
`"4:3"`  
`"1:1"`  
`"3:4"`  
`"2:3"`  
`"9:16"`  
`"1:2"`  
`"9:21"`  
`resolución`| Nivel de resolución de salida. Los tamaños 2K tienen aproximadamente el doble de píxeles que 1K (predeterminado: `"1K"`).| COMBO| Sí| `"1K"`  
`"2K"`  
`texto_descriptivo_negativo`| Qué mostrar menos. No tiene efecto con una escala de guía de 1 (predeterminado: vacío).| STRING| Sí| Texto multilínea (hasta 32000 caracteres)  
`mejorar_texto_descriptivo`| Permite que MOSS reescriba el prompt con más detalle, lo que ayuda más a los prompts cortos. Los resultados varían incluso con la misma semilla. No se usa ni se cobra cuando hay cuadros delimitadores conectados (predeterminado: False).| BOOLEAN| Sí| False  
True  
`semilla`| Semilla para la generación (predeterminado: 42).| INT| Sí| 0 a 2147483647  
`escala_de_guía`| Qué tan fielmente seguir el prompt. MOSS recomienda de 3 a 6, más alto para prompts cortos (predeterminado: 3.0).| FLOAT| Sí| 1.0 a 10.0 (paso: 0.1)  
`pasos`| Menos pasos son más rápidos pero menos detallados. MOSS recomienda al menos 50 (predeterminado: 50).| INT| Sí| 1 a 100  
`marca_de_agua`| Si se agrega una marca de agua “AI generated” a la imagen (predeterminado: False).| BOOLEAN| Sí| False  
True  
  
**Nota:** El prompt debe contener al menos un carácter y ambos prompts están limitados a 32000 caracteres. Cuando hay cuadros delimitadores conectados, el prompt se envía como una descripción de diseño construida a partir de los cuadros, y `prompt_enhance` se ignora y no se cobra.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`IMAGE`| La imagen generada.| IMAGE  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MossImageNode/es.md)

* * *

**Source fingerprint (SHA-256):** `75353d181e379346a63c3f719a308d74aa8c4de1ab0883c9db06f89da5e1c7c9`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/MossImageNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/MossImageNode)

[Conjunto de iconos de Quiver](https://docs.comfy.org/es/built-in-nodes/QuiverIconsNode)[Anthropic Claude](https://docs.comfy.org/es/built-in-nodes/ClaudeNode)
