---
url: https://docs.comfy.org/es/built-in-nodes/PrunaReplaceNode/
title: PrunaReplaceNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.223300+00:00
---

# PrunaReplaceNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/PrunaReplaceNode/

Pruna

# PrunaReplaceNode - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Reemplaza a una o dos personas en un video por las personas de tus fotos usando Pruna P-Video-2 Pro Replace.

Copiar páginaCopiar página

Reemplaza a una o dos personas en un video por las personas de tus fotos usando Pruna P-Video-2 Pro Replace. Se conservan el movimiento, la cámara y el sonido del video, y la salida se renderiza a 24 fps.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`video`| Video de origen, de 1 a 120 segundos de duración, con una relación de aspecto de 1:4 a 4:1.| VIDEO| Sí| 1 a 120 segundos; relación de aspecto 1:4 a 4:1  
`images`| Una foto por cada persona nueva. Dos fotos corresponden a dos personas: sin un prompt, reemplazan a las personas de izquierda a derecha y, si el video muestra solo a una persona, se agrega una segunda.| AUTOGROW| Sí| 1 a 2 imágenes  
`prompt`| Opcional: quién se convierte en quién. Si el video tiene varias personas o cortes, indica a quién reemplazar en cada toma; por ejemplo: «En cada toma, reemplaza solo a la mujer joven por la mujer de la imagen 1. Mantén al hombre mayor sin cambios». (predeterminado: vacío) Hasta 5000 caracteres.| STRING| Sí| Hasta 5000 caracteres  
`resolution`| Resolución de salida (predeterminado: `"768p"`).| COMBO| Sí| `"480p"`  
`"768p"`  
`"1080p"`  
`"2k"`  
`"4k"`  
`seed`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla (predeterminado: 42).| INT| Sí| 0 a 2147483647  
Paso: 1  
  
**Notas:**

  * Conecta al menos una foto de la persona nueva; el nodo lanza un error cuando no hay ninguna foto conectada.
  * El video de origen debe durar de 1 a 120 segundos y tener una relación de aspecto de 1:4 a 4:1. El prompt acepta como máximo 5000 caracteres.
  * Cuando el video de origen tiene una pista de audio, esta se conserva en la salida.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`video`| El video con las personas reemplazadas.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrunaReplaceNode/es.md)

* * *

**Source fingerprint (SHA-256):** `fdc507c234137b3894d21dc7eef80319604985011ad71d0f8abaddae513fab08`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/PrunaReplaceNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/PrunaReplaceNode)

[PrunaLipsyncNode](https://docs.comfy.org/es/built-in-nodes/PrunaLipsyncNode)[Pruna P-Video-2 de texto a vídeo](https://docs.comfy.org/es/built-in-nodes/PrunaTextToVideoNode)
