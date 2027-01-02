---
url: https://docs.comfy.org/es/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes/
title: Codificar c\u00f3digos de audio de ACE Music Flash con YuE2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:21.267979+00:00
---

# Codificar códigos de audio de ACE Music Flash con YuE2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes/

Yue2

# Codificar códigos de audio de ACE Music Flash con YuE2 - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo YuE2 Encode ACE Music Flash Audio Codes codifica los códigos de audio producidos por ACE Music Flash Generate Music con el codificador de texto YuE2.

Copiar páginaCopiar página

El nodo YuE2 Encode ACE Music Flash Audio Codes codifica los códigos de audio producidos por ACE Music Flash Generate Music con el codificador de texto YuE2. Tokeniza el estilo y la letra junto con esos códigos de audio y devuelve condicionamiento YuE2 junto con la duración en segundos, que se conecta a Empty YuE2 Latent Audio.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`clip`| CLIP del checkpoint YuE2.| CLIP| Sí| N/A  
`condicionamiento`| Condicionamiento de ACE Music Flash Generate Music.| CONDITIONING| Sí| N/A  
`estilo`| Descripción textual del estilo musical. Admite varias líneas y prompts dinámicos.| STRING| Sí| Texto multilínea  
`letra`| La letra que se va a codificar. Admite varias líneas y prompts dinámicos.| STRING| Sí| Texto multilínea  
  
**Nota:** La entrada `conditioning` debe contener exactamente una secuencia de códigos de audio de ACE Music Flash Generate Music, y el CLIP debe provenir de un checkpoint YuE2; de lo contrario, el nodo lanza un error.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`CONDITIONING`| Condicionamiento YuE2 construido a partir del estilo, la letra y los códigos de audio de entrada.| CONDITIONING  
`segundos`| Duración de la música codificada en segundos. Conéctalo a Empty YuE2 Latent Audio.| FLOAT  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/YuE2EncodeAceMusicFlashAudioCodes/es.md)

* * *

**Source fingerprint (SHA-256):** `cc0eef8a124e1c62db156bdc9a1434763b034de77e1671e909615aa12d82d8a8`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes)

[SheetSage2 Audio a ABC](https://docs.comfy.org/es/built-in-nodes/SheetSage2AudioToABC)[YuE2 Generar ABC](https://docs.comfy.org/es/built-in-nodes/YuE2GenerateABC)
