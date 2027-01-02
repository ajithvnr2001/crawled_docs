---
url: https://docs.comfy.org/es/built-in-nodes/MetaMuseVideoExtendApi/
title: Extensi\u00f3n de v\u00eddeo Meta Muse - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.295617+00:00
---

# Extensión de vídeo Meta Muse - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/MetaMuseVideoExtendApi/

Meta

# Extensión de vídeo Meta Muse - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Meta Muse Video Extend continúa un video existente guiado por un prompt de texto, utilizando el modelo Muse Video de Meta.

Copiar páginaCopiar página

Meta Muse Video Extend continúa un video existente guiado por un prompt de texto, utilizando el modelo Muse Video de Meta.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`modelo`| Modelo a usar.| DYNAMIC_COMBO| Sí| `"muse-video-2.0"`  
  
Al seleccionar un modelo en la lista, se muestran las configuraciones que admite ese modelo. El único modelo disponible es `muse-video-2.0`; sus configuraciones se enumeran a continuación.

### Entradas de muse-video-2.0

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`video`| Video que se extenderá. Se factura por segundo de video de entrada.| VIDEO| Sí| 4 a 30 segundos  
`prompt`| Describe cómo continúa el video (al menos 1 carácter).| STRING| Sí| Texto multilínea (al menos 1 carácter)  
`ratio`| Relación de aspecto del video de salida.| COMBO| Sí| `"16:9"`  
`"9:16"`  
`"4:3"`  
`"3:4"`  
`"1:1"`  
`"21:9"`  
`duration`| Duración del video añadido en segundos (predeterminado: 10).| INT| Sí| 4 a 30  
`seed`| Semilla para determinar si el nodo debe volver a ejecutarse; la API no admite semilla, por lo que los resultados reales no son deterministas independientemente de este valor (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
**Nota:** El video de entrada debe tener 24 fps, al menos 4 segundos de duración, como máximo 50 MB cuando se codifica como MP4 y uno de estos tamaños: 1280x720, 720x1280, 960x720, 720x960, 720x720 o 1680x720. El prompt debe contener al menos un carácter.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`VIDEO`| El video extendido con audio.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MetaMuseVideoExtendApi/es.md)

* * *

**Source fingerprint (SHA-256):** `8a770cf07270fb8e00b48470ff2f516434603cf9fafd0b3cfc57071cf89c05ef`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/MetaMuseVideoExtendApi.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/MetaMuseVideoExtendApi)

[Edición de vídeo Meta Muse](https://docs.comfy.org/es/built-in-nodes/MetaMuseVideoEditApi)[Viggle Video Remix](https://docs.comfy.org/es/built-in-nodes/ViggleVideoRemixNode)
