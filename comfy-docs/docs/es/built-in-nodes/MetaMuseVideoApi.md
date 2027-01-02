---
url: https://docs.comfy.org/es/built-in-nodes/MetaMuseVideoApi/
title: Meta Muse Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.742077+00:00
---

# Meta Muse Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/MetaMuseVideoApi/

Meta

# Meta Muse Video - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Meta Muse Video genera un video con audio a partir de un prompt de texto usando el modelo Muse Video de Meta.

Copiar páginaCopiar página

Meta Muse Video genera un video con audio a partir de un prompt de texto usando el modelo Muse Video de Meta. Las imágenes de referencia y los clips de audio son opcionales: una única imagen de referencia se usa como primer fotograma, y el prompt puede referirse a las entradas conectadas como @Image1, @Audio1, etc.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`modelo`| Modelo a usar.| DYNAMIC_COMBO| Sí| `"muse-video-2.0"`  
  
Seleccionar un modelo en la lista muestra la configuración que admite ese modelo. El único modelo disponible es `muse-video-2.0`; su configuración se enumera a continuación.

### Entradas de muse-video-2.0

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`reference_images`| Hasta 20 imágenes de referencia. Una única imagen se usa como primer fotograma. Ranura ampliable: conecta imágenes a `image_1` hasta `image_20`.| AUTOGROW| Sí| Hasta 20 imágenes  
`reference_audios`| Hasta 5 clips de audio de referencia. Ranura ampliable: conecta clips de audio a `audio_1` hasta `audio_5`.| AUTOGROW| Sí| Hasta 5 clips de audio  
`prompt`| Describe el video. Refiérete a las entradas conectadas como @Image1, @Audio1, …, numeradas en el orden de entrada (al menos 1 carácter).| STRING| Sí| Texto multilínea (al menos 1 carácter)  
`ratio`| Relación de aspecto del video de salida.| COMBO| Sí| `"16:9"`  
`"9:16"`  
`"4:3"`  
`"3:4"`  
`"1:1"`  
`"21:9"`  
`duration`| Duración del video de salida en segundos (predeterminado: 10).| INT| Sí| 4 a 30  
`seed`| Semilla para determinar si el nodo debe volver a ejecutarse; la API no tiene semilla, por lo que los resultados reales no son deterministas independientemente de este valor (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
**Nota:** El prompt debe contener al menos un carácter. El parámetro `seed` solo controla cuándo se vuelve a ejecutar el nodo; no se envía a la API, por lo que los resultados generados no son deterministas.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`VIDEO`| El video generado con audio.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MetaMuseVideoApi/es.md)

* * *

**Source fingerprint (SHA-256):** `a5a4706c27a9c39f4441c0017a294efdf8ee9354b6becf3234aa7964f8e6eda8`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/MetaMuseVideoApi.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/MetaMuseVideoApi)

[Viggle Remake](https://docs.comfy.org/es/built-in-nodes/ViggleRemakeNode)[Edición de vídeo Meta Muse](https://docs.comfy.org/es/built-in-nodes/MetaMuseVideoEditApi)
