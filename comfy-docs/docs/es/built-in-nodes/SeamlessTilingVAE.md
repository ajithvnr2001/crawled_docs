---
url: https://docs.comfy.org/es/built-in-nodes/SeamlessTilingVAE/
title: Mosaico sin uniones (VAE) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:30.103279+00:00
---

# Mosaico sin uniones (VAE) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/SeamlessTilingVAE/

Parches

# Mosaico sin uniones (VAE) - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Hace que el VAE codifique y decodifique con los bordes de la imagen envueltos, de modo que las imágenes en mosaico no tengan costuras.

Copiar páginaCopiar página

Hace que el VAE codifique y decodifique con los bordes de la imagen envueltos, de modo que las imágenes en mosaico no tengan costuras. Úsalo junto con Seamless Tiling, que parchea el modelo de la misma manera.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`vae`| VAE a parchear.| VAE| Sí| -  
`tile_x`| Envuelve los bordes izquierdo y derecho (predeterminado: True).| BOOLEAN| Sí| True / False  
`tile_y`| Envuelve los bordes superior e inferior (predeterminado: True).| BOOLEAN| Sí| True / False  
  
**Nota:** Establece ambas opciones en false cuando la imagen no deba repetirse en mosaico, de modo que sus bordes opuestos no se mezclen entre sí.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`vae`| El VAE parcheado con la envoltura de bordes habilitada.| VAE  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeamlessTilingVAE/es.md)

* * *

**Source fingerprint (SHA-256):** `bfbdf592d3f211b00dbbbef603765e74b158d8a6d4ddfea2137aeb86747fdf8c`

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/SeamlessTilingVAE.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/SeamlessTilingVAE)

[Mosaico sin uniones](https://docs.comfy.org/es/built-in-nodes/SeamlessTiling)[Guía adaptativa proyectada](https://docs.comfy.org/es/built-in-nodes/APG)
