---
url: https://docs.comfy.org/es/built-in-nodes/Magi2TextToVideoApi/
title: MAGI-2 de texto a video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:33.949009+00:00
---

# MAGI-2 de texto a video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Magi2TextToVideoApi/

Video

# MAGI-2 de texto a video - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Genera un video a partir de un prompt de texto con el modelo MAGI-2.

Copiar páginaCopiar página

Genera un video a partir de un prompt de texto con el modelo MAGI-2. El nodo envía el prompt y los ajustes seleccionados a la API de MAGI y devuelve un video de 1080p de 4 a 30 segundos con audio nativo cuando `generate_audio` está activado. El resultado varía entre ejecuciones incluso cuando la semilla no cambia.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`indicación`| Descripción de texto del video a generar. Debe contener al menos un carácter que no sea un espacio en blanco. Predeterminado: vacío.| STRING| Sí| Texto multilínea, hasta 15,000 caracteres  
`duración`| Duración del video de salida en segundos. Predeterminado: 5.| INT| Sí| 4 a 30 segundos (paso 1)  
`relación_de_aspecto`| Relación de aspecto del video de salida. Predeterminado: 16:9.| COMBO| Sí| ”16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4"  
"21:9”  
`resolución`| Resolución del video de salida.| COMBO| Sí| ”1080p”  
`generar_audio`| Indica si el video de salida contiene una pista de audio nativa. Predeterminado: true.| BOOLEAN| Sí| true  
false  
`semilla`| Semilla utilizada para la generación. Cambiar la semilla vuelve a ejecutar el nodo; los resultados de MAGI-2 varían incluso con la misma semilla. Predeterminado: 42.| INT| Sí| 0 a 4294967295  
  
## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`video`| El archivo de video generado. Incluye una pista de audio cuando `generate_audio` está habilitado.| VIDEO  
  
**Restricciones:**

  * El prompt es obligatorio; se rechaza un prompt vacío o que solo contenga espacios en blanco.
  * `duración` solo acepta segundos enteros, de 4 a 30.



> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Magi2TextToVideoApi/es.md)

* * *

**Source fingerprint (SHA-256):** `02ac46f508842236ee20904b31cd9fdf665fac9a14eb2bc0a7245170f5f71157`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Magi2TextToVideoApi.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Magi2TextToVideoApi)

[Pruna P-Video-2 Pro de referencia a video](https://docs.comfy.org/es/built-in-nodes/PrunaReferenceToVideoNode)[MAGI-2 de imagen a video](https://docs.comfy.org/es/built-in-nodes/Magi2ImageToVideoApi)
