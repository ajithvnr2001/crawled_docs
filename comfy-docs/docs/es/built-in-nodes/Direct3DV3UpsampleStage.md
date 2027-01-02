---
url: https://docs.comfy.org/es/built-in-nodes/Direct3DV3UpsampleStage/
title: Etapa de aumento de resoluci\u00f3n de Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.585744+00:00
---

# Etapa de aumento de resolución de Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Direct3DV3UpsampleStage/

Direct3d V3

# Etapa de aumento de resolución de Direct3D-V3 - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Direct3D-V3 Upsample Stage configura la siguiente etapa de la cascada a partir del latente muestreado de la etapa anterior: decodifica el latente y

Copiar páginaCopiar página

El nodo Direct3D-V3 Upsample Stage configura la siguiente etapa de la cascada a partir del latente muestreado de la etapa anterior: decodifica el latente y voxeliza la malla a una resolución mayor, reutilizando las características de imagen de la primera etapa.

## Entradas

Parámetro| Descripción| Tipo de datos| Requerido| Rango  
---|---|---|---|---  
`positivo`| La condicionante positiva de la etapa anterior.| CONDITIONING| Sí| N/A  
`muestras`| El latente muestreado de la etapa anterior.| LATENT| Sí| N/A  
`resolución`| Cuadrícula SDF de esta etapa; utilice el modelo de la misma resolución (predeterminado: `"1024"`).| COMBO| Sí| `"1024"`  
`"1536"`  
  
**Nota:** La entrada positive debe provenir de un nodo Direct3D-V3 Conditioning o de un Upsample Stage anterior; de lo contrario, el nodo genera un error.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`positivo`| Condicionante positiva para esta etapa.| CONDITIONING  
`negativo`| Condicionante negativa para esta etapa.| CONDITIONING  
`LATENT`| El latente producido para esta etapa, para alimentar a un muestreador; el latente muestreado pasa al siguiente Upsample Stage.| LATENT  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3UpsampleStage/es.md)

* * *

**Source fingerprint (SHA-256):** `2cde6240d7960bac894d1783dffb9397108798f4e68ab4f79cd3fce62808dff7`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Direct3DV3UpsampleStage.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Direct3DV3UpsampleStage)

[Acondicionamiento Direct3D-V3](https://docs.comfy.org/es/built-in-nodes/Direct3DV3Conditioning)[Audio latente Ace Step 1.5 vacío](https://docs.comfy.org/es/built-in-nodes/EmptyAceStep1.5LatentAudio)
