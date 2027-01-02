---
url: https://docs.comfy.org/es/built-in-nodes/ViggleVideoRemixNode/
title: Viggle Video Remix - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.793515+00:00
---

# Viggle Video Remix - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/ViggleVideoRemixNode/

Viggle

# Viggle Video Remix - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Viggle Video Remix reemplaza a la persona principal de un video con un personaje de una imagen, conservando el movimiento del video

Copiar páginaCopiar página

El nodo Viggle Video Remix reemplaza a la persona principal de un video con un personaje de una imagen, conservando el movimiento del video, mediante la API de Viggle. El costo escala con la duración de salida.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de dato| Requerido| Rango  
---|---|---|---|---  
`imagen`| El personaje que reemplaza a la persona principal del video. Una imagen.| IMAGE| Sí| N/A  
`video`| La fuente de movimiento. Solo se reemplaza a la persona principal (al frente, al centro); las demás permanecen. 0.5-90 s, hasta 100 MB.| VIDEO| Sí| 0.5 a 90 segundos  
`modelo`| V4 conserva las proporciones y los detalles del personaje; V3 adelgaza al personaje hacia proporciones humanas (predeterminado: `"V4"`).| COMBO| Sí| `"V3"`  
`"V4"`  
`fondo`| original conserva la escena del video; solid pinta un color plano detrás del personaje.| DYNAMIC_COMBO| Sí| `"original"`  
`"solid"`  
`semilla`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
### Entradas de sólido

Se muestran cuando `background` está configurado en `"solid"`.

Parámetro| Descripción| Tipo de dato| Requerido| Rango  
---|---|---|---|---  
`color`| Color de fondo plano pintado detrás del personaje (predeterminado: `"#00b140"`).| COLOR| Sí| N/A  
  
**Nota:** La entrada de imagen debe contener exactamente una imagen; se rechaza un lote. El video se convierte a MP4 (H.264) antes de la carga, las dimensiones impares se recortan a pares y se rechaza un video de más de 100 MB.

## Salidas

Nombre de salida| Descripción| Tipo de dato  
---|---|---  
`VIDEO`| El video remezclado.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViggleVideoRemixNode/es.md)

* * *

**Source fingerprint (SHA-256):** `bf9b471baf486aca8ce5197470bd36af44eb0f8086b3ee98760fa99655d248b4`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/ViggleVideoRemixNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/ViggleVideoRemixNode)

[Extensión de vídeo Meta Muse](https://docs.comfy.org/es/built-in-nodes/MetaMuseVideoExtendApi)[Viggle Video Remix (Transparente)](https://docs.comfy.org/es/built-in-nodes/ViggleVideoRemixTransparentNode)
