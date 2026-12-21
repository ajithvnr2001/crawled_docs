---
url: https://docs.comfy.org/es/built-in-nodes/RecastProNode/
title: Recast Pro - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:29.511538+00:00
---

# Recast Pro - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/RecastProNode/

Video

# Recast Pro - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Reemplaza a una o dos personas o animales en un video por los de tus fotos, manteniendo el movimiento, la cámara, los cortes y el sonido del video.

Copiar páginaCopiar página

Reemplaza a una o dos personas o animales en un video por los de tus fotos, manteniendo el movimiento, la cámara, los cortes y el sonido del video. Conecta el clip de origen y de 1 a 10 fotos de referencia; un prompt opcional indica quién se convierte en quién.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`video`| Video de origen, de 5 a 45 segundos de duración, de al menos 256x256.| VIDEO| Sí| 5 a 45 segundos  
`reference_images`| De 1 a 10 fotos de la nueva persona o animal, o de los dos nuevos sujetos, de al menos 256x256 con una relación de aspecto de 0.4 a 2.5. Sin un prompt, todas las fotos deben mostrar al mismo sujeto.| AUTOGROW| Sí| 1 a 10 imágenes  
`prompt`| Opcional: quién se convierte en quién. Haz referencia a las fotos como @Image1, @Image2, …, p. ej., ‘Reemplaza al hombre de la izquierda por @Image1, y a la mujer por @Image2.’ Nombra todas las fotos o ninguna. Como máximo, dos personas o animales. Predeterminado: cadena vacía.| STRING| Sí| 0 a 20000 caracteres  
`keep_original_outfit`| Activado: las nuevas personas siempre conservan la ropa de las personas a las que reemplazan. Desactivado: también la conservan, salvo que el prompt solicite el atuendo de las fotos. Predeterminado: False.| BOOLEAN| Sí| True  
False  
`resolution`| Resolución de salida. Predeterminado: `"720p"`.| COMBO| Sí| `"480p"`  
`"720p"`  
`"1080p"`  
`seed`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla. Predeterminado: 42.| INT| Sí| 0 a 2147483647  
  
**Restricciones y comportamiento:**

  * El video de origen debe durar de 5 a 45 segundos y tener al menos 256x256 píxeles.
  * Cada foto de referencia debe tener al menos 256x256 píxeles con una relación de aspecto entre 0.4 y 2.5.
  * Cuando el prompt nombra alguna foto, todas las fotos conectadas deben nombrarse, y un nombre que exceda la cantidad de fotos conectadas genera un error. Nombrar todas las fotos o no nombrar ninguna son las únicas opciones válidas.
  * El prompt está limitado a 20000 caracteres.
  * La salida abarca como máximo a dos personas o animales; se conservan el movimiento, los movimientos de cámara, los cortes y el audio del clip de origen.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`video`| El video resultante: el clip de origen con las personas o animales sustituidos por tus fotos de referencia.| VIDEO  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecastProNode/es.md)

* * *

**Source fingerprint (SHA-256):** `3146b6b577ef6874d0f7bea76e4e854e8d72bea821313a800832e0cab803aff5`

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/RecastProNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/RecastProNode)

[Texto a vídeo PixVerse V7](https://docs.comfy.org/es/built-in-nodes/PixverseV7TextToVideoNode)[VEED Fabric 2.0](https://docs.comfy.org/es/built-in-nodes/VeedFabric2Node)
