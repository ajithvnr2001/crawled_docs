---
url: https://docs.comfy.org/es/built-in-nodes/EmptyAceMusicFlashLatentAudio/
title: EmptyAceMusicFlashLatentAudio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:54.162084+00:00
---

# EmptyAceMusicFlashLatentAudio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/EmptyAceMusicFlashLatentAudio/

Latente

# EmptyAceMusicFlashLatentAudio - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Crea un latente de audio vacío para el modelo ACE Music v1 Flash, dimensionado según el número de segundos solicitado.

Copiar páginaCopiar página

Crea un latente de audio vacío para el modelo ACE Music v1 Flash, dimensionado según el número de segundos solicitado. Conecta el latente donde se espera un latente y conecta la salida `seconds` de ACE Music Flash Generate Music a la entrada `seconds` de este nodo para que el latente siga coincidiendo con la canción cuando esta termine antes de la duración máxima.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`seconds`| Duración del latente de audio en segundos (predeterminado: 30).| FLOAT| Sí| 0.04 a 600 (paso: 0.04)  
`batch_size`| Número de muestras del latente en el lote (predeterminado: 1).| INT| Sí| 1 a 4096  
  
## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`LATENT`| El latente de audio vacío, con 128 canales y un fotograma por cada 1/25 de segundo de audio.| LATENT  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyAceMusicFlashLatentAudio/es.md)

* * *

**Source fingerprint (SHA-256):** `4a22e55b49ddae5fd02170fb7a32fa9affa95b0a47f1dbe6a99b38bdd71bbb8d`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/EmptyAceMusicFlashLatentAudio.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/EmptyAceMusicFlashLatentAudio)

[Escalado latent de MiniMax H3 con modelo](https://docs.comfy.org/es/built-in-nodes/MiniMaxH3LatentUpscaleWithModel)[Cargar codificador de audio](https://docs.comfy.org/es/built-in-nodes/AudioEncoderLoader)
