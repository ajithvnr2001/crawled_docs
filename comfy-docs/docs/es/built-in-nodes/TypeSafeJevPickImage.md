---
url: https://docs.comfy.org/es/built-in-nodes/TypeSafeJevPickImage/
title: TypeSafe Jev (Elegir imagen) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:35.385275+00:00
---

# TypeSafe Jev (Elegir imagen) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/TypeSafeJevPickImage/

Text

# TypeSafe Jev (Elegir imagen) - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo TypeSafe Jev (Pick Image) elige una imagen de un lote.

Copiar páginaCopiar página

El nodo TypeSafe Jev (Pick Image) elige una imagen de un lote. Conecta el mismo lote de imágenes a Get Image from Batch junto con `index` para conservar la imagen elegida, o lee `confidence` para decidir si la elección es suficientemente buena. Este es un nodo de API: se ejecuta en los servidores de Comfy y requiere una cuenta de Comfy.org con créditos.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`model`| Modelo Jev que se va a usar. Actualmente solo hay un modelo disponible: `jev-1.14.0`.| COMBO| Sí| `"jev-1.14.0"`  
`question`| Qué imagen elegir. Conecta el prompt a `text` para elegir la imagen que mejor coincida con él (predeterminado: `Which image best matches the prompt in text? If there is no text, which image has the best quality?`).| STRING| Sí| 1 a 1000 caracteres  
`images`| Las imágenes entre las que elegir. Una entrada por lotes cuenta una vez por imagen, por lo que cada imagen del lote es una candidata. El lado largo de cada imagen se limita según el tamaño del lote antes de la carga: 1568 px para hasta 4 imágenes, 1024 px para hasta 8, 768 px para hasta 16 y 512 px para hasta 32, así que un lote más grande puede reducir el detalle en cada imagen.| IMAGE| Sí| 2 a 32 imágenes  
`text`| El texto sobre el que trata la pregunta, como el prompt con el que se generaron las imágenes.| STRING| No| 0 a 3000 caracteres  
  
**Notas:**

  * El nodo genera un error cuando se conectan menos de 2 o más de 32 imágenes.
  * `index` cuenta desde 0, que es la posición que espera Get Image from Batch.
  * La facturación se basa en tokens; la insignia de precio del nodo muestra la tarifa aproximada por 1 millón de tokens.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`index`| Posición de la imagen elegida en el lote, empezando en 0.| INT  
`confidence`| Nivel de certeza de Jev, de 0 (sin un ganador claro) a 1 (certeza total).| FLOAT  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TypeSafeJevPickImage/es.md)

* * *

**Source fingerprint (SHA-256):** `432ee9ba69ebc0b452de4b52e94abdc56a65dc694a463a3654efb62b172c7b93`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/TypeSafeJevPickImage.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/TypeSafeJevPickImage)

[TypeSafe Jev (Elegir)](https://docs.comfy.org/es/built-in-nodes/TypeSafeJevChoice)[TypeSafe Jev (Puntuación)](https://docs.comfy.org/es/built-in-nodes/TypeSafeJevScore)
