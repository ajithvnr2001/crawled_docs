---
url: https://docs.comfy.org/es/built-in-nodes/ByteDanceSeedAudio15StemSeparation/
title: Separaci\u00f3n de pistas de ByteDance Seed Audio 1.5 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:08.518928+00:00
---

# Separación de pistas de ByteDance Seed Audio 1.5 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/ByteDanceSeedAudio15StemSeparation/

Audio

# Separación de pistas de ByteDance Seed Audio 1.5 - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Separa el audio en una pista de voces, una pista de efectos de sonido y una pista de música con ByteDance Seed Audio 1.5.

Copiar páginaCopiar página

Separa el audio en una pista de voces, una pista de efectos de sonido y una pista de música con ByteDance Seed Audio 1.5. Funciona mejor con diálogos, películas y videos; las canciones a menudo son rechazadas por el filtro de contenido de ByteDance.

## Entradas

Parámetro| Descripción| Tipo de dato| Obligatorio| Rango  
---|---|---|---|---  
`audio`| Audio que se va a separar, de 2 segundos a 6 minutos. Solo se utiliza el primer canal de una entrada multicanal.| AUDIO| Sí| 2 segundos a 6 minutos  
`seed`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla. (predeterminado: 42)| INT| Sí| 0 a 2147483647  
  
**Restricciones:**

  * El audio debe durar entre 2 segundos y 6 minutos.
  * El audio multicanal se reduce a su primer canal antes de la carga; los demás canales se ignoran.
  * El nodo se detiene con un error cuando el servicio devuelve menos de tres pistas, lo que ocurre cuando el filtro de contenido rechaza la entrada, por ejemplo, en muchas canciones.



## Salidas

Nombre de salida| Descripción| Tipo de dato  
---|---|---  
`vocals`| La pista de voz aislada (habla o canto).| AUDIO  
`effects`| La pista de efectos de sonido aislada.| AUDIO  
`music`| La pista de música de fondo aislada.| AUDIO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDanceSeedAudio15StemSeparation/es.md)

* * *

**Source fingerprint (SHA-256):** `c07d4f3e6331bc6ae3ed6eaf1f34c9dba83031bda979ddf3b9f9cef40372fb26`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/ByteDanceSeedAudio15StemSeparation.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/ByteDanceSeedAudio15StemSeparation)

[ByteDance Seed Audio 1.5](https://docs.comfy.org/es/built-in-nodes/ByteDanceSeedAudio15)[Vídeo a audio de ByteDance Seed Audio 1.5](https://docs.comfy.org/es/built-in-nodes/ByteDanceSeedAudio15VideoToAudio)
