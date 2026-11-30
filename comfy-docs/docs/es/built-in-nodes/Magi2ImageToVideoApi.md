---
url: https://docs.comfy.org/es/built-in-nodes/Magi2ImageToVideoApi/
title: MAGI-2 de imagen a video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:34.169944+00:00
---

# MAGI-2 de imagen a video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Magi2ImageToVideoApi/

Video

# MAGI-2 de imagen a video - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Anima un primer fotograma, o se desplaza desde un primer fotograma hasta un último fotograma, con el modelo MAGI-2.

Copiar páginaCopiar página

Anima un primer fotograma, o se desplaza desde un primer fotograma hasta un último fotograma, con el modelo MAGI-2. El nodo sube los fotogramas, envía el prompt y la configuración a la API de MAGI, y devuelve un video de 1080p de 4 a 30 segundos con audio nativo cuando `generate_audio` está activado. El resultado varía entre ejecuciones incluso cuando la semilla no cambia.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`primer_fotograma`| Imagen utilizada como primer fotograma del video.| IMAGE| Sí| -  
`indicación`| Descripción textual del movimiento y el contenido del video. Debe contener al menos un carácter que no sea espacio en blanco. Predeterminado: vacío.| STRING| Sí| Texto multilínea, hasta 15,000 caracteres  
`duración`| Duración del video de salida en segundos. Predeterminado: 5.| INT| Sí| 4 a 30 segundos (paso 1)  
`relación_de_aspecto`| Relación de aspecto del video de salida. Con “auto”, se usa la relación más cercana al primer fotograma y MAGI-2 estira los fotogramas a esa relación. Predeterminado: auto.| COMBO| Sí| ”auto"  
"16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4"  
"21:9”  
`resolución`| Resolución del video de salida.| COMBO| Sí| ”1080p”  
`generar_audio`| Indica si el video de salida contiene una pista de audio nativa. Predeterminado: true.| BOOLEAN| Sí| true  
false  
`semilla`| Semilla utilizada para la generación. Cambiar la semilla vuelve a ejecutar el nodo; los resultados de MAGI-2 varían incluso con la misma semilla. Predeterminado: 42.| INT| Sí| 0 a 4294967295  
`último_fotograma`| Imagen utilizada como último fotograma del video. Déjala sin conectar para generar solo a partir del primer fotograma.| IMAGE| No| -  
  
## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`video`| El archivo de video generado. Incluye una pista de audio cuando `generate_audio` está habilitado.| VIDEO  
  
**Restricciones:**

  * El prompt es obligatorio; se rechaza un prompt vacío o que solo contenga espacios en blanco.
  * `duración` acepta solo segundos enteros, de 4 a 30.
  * Con `aspect_ratio` establecido en “auto”, los fotogramas se estiran a la relación más cercana al primer fotograma.



> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Magi2ImageToVideoApi/es.md)

* * *

**Source fingerprint (SHA-256):** `249b7ddca0219f1ecb2fcab23d54926b0c2ba1b1e6b315b2c3043b3de8d23da6`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Magi2ImageToVideoApi.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Magi2ImageToVideoApi)

[MAGI-2 de texto a video](https://docs.comfy.org/es/built-in-nodes/Magi2TextToVideoApi)[MAGI-2 de referencia a video](https://docs.comfy.org/es/built-in-nodes/Magi2ReferenceToVideoApi)
