---
url: https://docs.comfy.org/es/built-in-nodes/PixverseV7ImageToVideoNode/
title: PixVerse V7: Imagen a v\u00eddeo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:29.203774+00:00
---

# PixVerse V7: Imagen a vídeo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/PixverseV7ImageToVideoNode/

Video

# PixVerse V7: Imagen a vídeo - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Anima una imagen y la convierte en un video de hasta 60 segundos con PixVerse V7, opcionalmente con audio nativo.

Copiar páginaCopiar página

Anima una imagen y la convierte en un video de hasta 60 segundos con PixVerse V7, opcionalmente con audio nativo. La salida conserva la relación de aspecto de la imagen de entrada. Elige la calidad, la duración y los ajustes de audio; el nodo espera a que PixVerse termine y devuelve el video finalizado.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`image`| Imagen que se va a animar. Su relación de aspecto se conserva en la salida.| IMAGE| Sí| -  
`model`| Modelo y ajustes de generación.| DYNAMIC_COMBO| Sí| `"PixVerse V7"`  
  
### Entradas de PixVerse V7

Estas entradas aparecen cuando `model` se establece en `"PixVerse V7"`.

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`prompt`| Prompt opcional que describe el movimiento que se añadirá a la imagen. Predeterminado: cadena vacía.| STRING| Sí| 0 a 20000 caracteres  
`quality`| Resolución de salida. El tamaño exacto del fotograma depende de la relación de aspecto; p. ej., 480p es 854x480 en 16:9 y 640x640 en 1:1. Predeterminado: `"720p"`.| COMBO| Sí| `"480p"`  
`"720p"`  
`"1080p"`  
`"2k"`  
`duration_seconds`| Duración del video generado en segundos. Predeterminado: 5.| INT| Sí| 3 a 60  
`generate_audio`| Genera una pista de audio nativa junto con el video. Predeterminado: True.| BOOLEAN| Sí| True  
False  
`seed`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla. Predeterminado: 42.| INT| Sí| 0 a 2147483647  
  
**Restricciones y comportamiento:**

  * La imagen de entrada debe tener una relación de aspecto entre 1:4 y 4:1.
  * El `prompt` está limitado a 20000 caracteres y puede dejarse vacío.
  * El nodo espera a que PixVerse termine de generar el video y luego lo descarga. La solicitud falla con un error cuando PixVerse ya está ejecutando su número máximo de generaciones simultáneas, la cuenta del proveedor se queda sin créditos o la moderación de contenido rechaza la solicitud.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`VIDEO`| El video generado. Incluye una pista de audio nativa cuando `generate_audio` está habilitado.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PixverseV7ImageToVideoNode/es.md)

* * *

**Source fingerprint (SHA-256):** `52ee7152bf644af717a892a6264740ec4737b8ae06f31b8832b6f63cdb1a166f`

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/PixverseV7ImageToVideoNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/PixverseV7ImageToVideoNode)

[LtxApiVideoLayoutToRender](https://docs.comfy.org/es/built-in-nodes/LtxApiVideoLayoutToRender)[PixVerse V7: Referencia a vídeo](https://docs.comfy.org/es/built-in-nodes/PixverseV7ReferenceToVideoNode)
