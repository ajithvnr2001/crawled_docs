---
url: https://docs.comfy.org/es/built-in-nodes/Direct3DV3Decode/
title: Decodificar Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.661921+00:00
---

# Decodificar Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Direct3DV3Decode/

Direct3d V3

# Decodificar Direct3D-V3 - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Direct3D-V3 Decode extrae la superficie del SDF muestreado con Surface Nets, en el marco de la malla de entrada.

Copiar páginaCopiar página

El nodo Direct3D-V3 Decode extrae la superficie del SDF muestreado con Surface Nets, en el marco de la malla de entrada. Convierte el latente producido por un paso de muestreo de Direct3D-V3 de nuevo en una malla.

## Entradas

Parámetro| Descripción| Tipo de datos| Requerido| Rango  
---|---|---|---|---  
`muestras`| Filas latentes de SDF muestreadas que se van a decodificar. Cada fila se coloca en el marco de la malla de la que proviene.| LATENT| Sí| N/A  
  
**Nota:** Cuando el lote contiene una sola fila latente, la salida es una única malla; varias filas se empaquetan en un lote de mallas variable.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`malla`| La malla de superficie extraída.| MESH  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3Decode/es.md)

* * *

**Source fingerprint (SHA-256):** `223113801987132073fcccecf5e5f90bd005c205508cd20283a253313c895c49`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Direct3DV3Decode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Direct3DV3Decode)

[Audio latent vacío de ACE Music Flash](https://docs.comfy.org/es/built-in-nodes/EmptyAceMusicFlashLatentAudio)[Cargar codificador de audio](https://docs.comfy.org/es/built-in-nodes/AudioEncoderLoader)
