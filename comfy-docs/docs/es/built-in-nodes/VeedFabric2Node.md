---
url: https://docs.comfy.org/es/built-in-nodes/VeedFabric2Node/
title: VEED Fabric 2.0 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:29.964566+00:00
---

# VEED Fabric 2.0 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/VeedFabric2Node/

Video

# VEED Fabric 2.0 - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Convierte una imagen fija y una pista de voz en un video de una persona hablando con sincronización labial mediante VEED Fabric 2.0.

Copiar páginaCopiar página

Convierte una imagen fija y una pista de voz en un video de una persona hablando con sincronización labial mediante VEED Fabric 2.0. Pensado para tomas largas, de hasta 5 minutos; el video dura lo mismo que el audio.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`image`| Imagen con un rostro claramente visible. El video es 16:9, 9:16, 1:1 o cercano a 3:2 o 2:3; la imagen se recorta a la proporción más cercana de estas.| IMAGE| Sí| -  
`audio`| Voz a la que sincronizar los labios, de 1 a 300 segundos. Establece la duración del video.| AUDIO| Sí| 1 a 300 segundos  
`resolution`| Resolución de salida. Predeterminado: `"1080p"`.| COMBO| Sí| `"720p"`  
`"1080p"`  
`"2k"`  
`seed`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla. Predeterminado: 42.| INT| Sí| 0 a 2147483647  
  
**Restricciones y comportamiento:**

  * La pista de voz debe durar entre 1 y 300 segundos; el video dura lo mismo que el audio.
  * La imagen se recorta a la proporción de aspecto admitida más cercana: 16:9, 9:16, 1:1, 3:2 o 2:3.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`VIDEO`| El video de la persona hablando: la imagen de entrada animada para sincronizarse con la pista de voz.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedFabric2Node/es.md)

* * *

**Source fingerprint (SHA-256):** `47a63f668e3a532db689874bd6e6b60c8ce62043cafdc5c77dff67d83faf509c`

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/VeedFabric2Node.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/VeedFabric2Node)

[Recast Pro](https://docs.comfy.org/es/built-in-nodes/RecastProNode)[Viggle Remake](https://docs.comfy.org/es/built-in-nodes/ViggleRemakeNode)
