---
url: https://docs.comfy.org/es/built-in-nodes/TopazVideoHyperion/
title: TopazVideoHyperion - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.615761+00:00
---

# TopazVideoHyperion - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/TopazVideoHyperion/

Topaz

# TopazVideoHyperion - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Topaz Hyperion Video HDR & Bit Depth convierte un video SDR a HDR de 10 bits, o un video de 8 bits a 10 bits, con Topaz Hyperion.

Copiar páginaCopiar página

El nodo Topaz Hyperion Video HDR & Bit Depth convierte un video SDR a HDR de 10 bits, o un video de 8 bits a 10 bits, con Topaz Hyperion. La resolución y la velocidad de fotogramas permanecen iguales.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`video`| El video de entrada que se va a convertir. Hasta 9000 fotogramas.| VIDEO| Sí| -  
`model`| El modo de conversión de Hyperion. `"Hyperion 3 HDR"` convierte video SDR a HDR de 10 bits (PQ, BT.2020); `"Hyperion 3 Bit-Depth"` convierte video de 8 bits a 10 bits y lo mantiene en SDR.| DYNAMIC_COMBO| Sí| `"Hyperion 3 HDR"`  
`"Hyperion 3 Bit-Depth"`  
  
### Entradas de Hyperion 3 Bit-Depth

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`banding_removal`| Intensidad de eliminación de banding (predeterminado: 0.5).| FLOAT| Sí| 0.0 a 1.0 (paso 0.01)  
`noise_removal`| Intensidad de eliminación de ruido (predeterminado: 0.0).| FLOAT| Sí| 0.0 a 1.0 (paso 0.01)  
`compression_removal`| Intensidad de eliminación de artefactos de compresión (predeterminado: 0.5).| FLOAT| Sí| 0.0 a 1.0 (paso 0.01)  
  
**Restricciones importantes:**

  * `"Hyperion 3 HDR"` necesita una entrada SDR: un video HDR o HDR PQ genera un error. También requiere al menos 10 fotogramas.
  * El video de entrada puede tener como máximo 9000 fotogramas.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`video`| El video convertido.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TopazVideoHyperion/es.md)

* * *

**Source fingerprint (SHA-256):** `463929747a4821c1f120181949abba798d03c9fdffeb2c3b5b310f9831a7dd29`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/TopazVideoHyperion.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/TopazVideoHyperion)

[TopazVideoEnhanceV3](https://docs.comfy.org/es/built-in-nodes/TopazVideoEnhanceV3)[Google Veo 3 Primer-Último fotograma a video](https://docs.comfy.org/es/built-in-nodes/Veo3FirstLastFrameNode)
