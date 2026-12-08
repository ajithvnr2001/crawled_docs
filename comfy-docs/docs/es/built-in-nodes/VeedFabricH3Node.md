---
url: https://docs.comfy.org/es/built-in-nodes/VeedFabricH3Node/
title: VEED Fabric H3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:07.040411+00:00
---

# VEED Fabric H3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/VeedFabricH3Node/

Video

# VEED Fabric H3 - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Convierte una imagen fija y una pista de voz en un video parlante con sincronización labial usando VEED Fabric H3.

Copiar páginaCopiar página

Convierte una imagen fija y una pista de voz en un video parlante con sincronización labial usando VEED Fabric H3. El prompt puede dirigir gestos, objetos, emociones y movimiento de cámara; el video conserva la relación de aspecto de la imagen y tiene la misma duración que el audio.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`image`| Imagen con un rostro claramente visible. El video conserva su relación de aspecto.| IMAGE| Sí| -  
`audio`| Voz a la que sincronizar los labios, de 1 a 14 segundos. Establece la duración del video.| AUDIO| Sí| 1 a 14 segundos  
`prompt`| Opcional. Describe lo que quieres ver: gestos, objetos, emoción y un movimiento de cámara, por ejemplo `Lifts the mug, takes a sip, then keeps talking. Static camera.` No escribas las palabras habladas. (predeterminado: `""`)| STRING| Sí| -  
`seed`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla. (predeterminado: 42)| INT| Sí| 0 a 2147483647  
`resolution`| Lado corto del video. El modelo renderiza en 768p; 1080p y 2k se reescalan desde esa resolución. (predeterminado: `"768p"`)| COMBO| Sí| `"768p"`  
`"1080p"`  
`"2k"`  
  
**Restricciones:**

  * La imagen debe tener al menos 128 píxeles en el lado corto, con una relación de aspecto entre 1:4 y 4:1.
  * La pista de voz debe durar entre 1 y 14 segundos; establece la duración del video.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`VIDEO`| El video parlante: la imagen de entrada animada para coincidir con la pista de voz.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedFabricH3Node/es.md)

* * *

**Source fingerprint (SHA-256):** `529b07cda009100b29bbc5bb3ee14fca2f8301eb51ddfc0f5f3fba5233eb0ec3`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/VeedFabricH3Node.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/VeedFabricH3Node)

[MAGI-2 de referencia a video](https://docs.comfy.org/es/built-in-nodes/Magi2ReferenceToVideoApi)[LTX Video Compositing](https://docs.comfy.org/es/built-in-nodes/LtxApiVideoCompositing)
