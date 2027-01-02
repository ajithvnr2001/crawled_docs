---
url: https://docs.comfy.org/es/built-in-nodes/PrunaLipsyncNode/
title: PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.368030+00:00
---

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/PrunaLipsyncNode/

Pruna

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Sincroniza los labios de una persona en un video con una nueva locución usando Pruna P-Video-2 Pro Lipsync.

Copiar páginaCopiar página

Sincroniza los labios de una persona en un video con una nueva locución usando Pruna P-Video-2 Pro Lipsync. La locución se convierte en la banda sonora y la salida se renderiza a 24 fps.

## Entradas

Parámetro| Descripción| Tipo de dato| Obligatorio| Rango  
---|---|---|---|---  
`video`| Video con un rostro visible, de al menos 1 segundo de duración y hasta 200 MB en H.264 MP4. Con varios rostros, solo uno se sincroniza. La salida es de 1080p como máximo.| VIDEO| Sí| Al menos 1 segundo; hasta 200 MB en H.264 MP4  
`audio`| Nuevo audio de voz, de al menos 1 segundo de duración. La salida dura lo mismo que el más corto entre el video y el audio; al menos uno de ellos debe durar 60 segundos o menos.| AUDIO| Sí| Al menos 1 segundo  
`seed`| Semilla para la generación (predeterminado: 42). La misma semilla repite el resultado.| INT| Sí| 0 a 2147483647  
Paso: 1  
  
**Notas:**

  * El video necesita un rostro visible y debe durar al menos 1 segundo; el audio debe durar al menos 1 segundo.
  * La salida dura lo mismo que el más corto entre el video y el audio, por lo que al menos uno de ellos debe durar 60 segundos o menos o el nodo arroja un error.
  * El video puede ser de hasta 200 MB en H.264 MP4 y la salida es de 1080p como máximo.



## Salidas

Nombre de salida| Descripción| Tipo de dato  
---|---|---  
`video`| El video con la nueva locución sincronizada labialmente.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrunaLipsyncNode/es.md)

* * *

**Source fingerprint (SHA-256):** `1869a471b1e7bff76e47850f73831b6e14c1f08c4ddcac5665d834d381040734`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/PrunaLipsyncNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/PrunaLipsyncNode)

[Pruna P-Video-2 Imagen a vídeo](https://docs.comfy.org/es/built-in-nodes/PrunaImageToVideoNode)[PrunaReplaceNode](https://docs.comfy.org/es/built-in-nodes/PrunaReplaceNode)
