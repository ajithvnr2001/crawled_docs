---
url: https://docs.comfy.org/es/built-in-nodes/Hi3DTextureModelNode/
title: Hi3D: Modelo de textura - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:28.745173+00:00
---

# Hi3D: Modelo de textura - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Hi3DTextureModelNode/

3d

# Hi3D: Modelo de textura - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Pinta un modelo GLB existente a partir de una imagen de referencia con Hi3D.

Copiar páginaCopiar página

Pinta un modelo GLB existente a partir de una imagen de referencia con Hi3D. Se conserva la geometría y solo cambia la superficie, por lo que vuelve a texturizar un escaneo o un modelo de arcilla sin remallar.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`modelo_3d`| Cualquier modelo GLB, texturizado o no. Se conserva la geometría.| FILE3D| Sí| GLB  
`imagen`| Imagen de referencia que aporta los nuevos colores.| IMAGE| Sí| Imagen única  
`modelo`| Nivel de textura. `"Flash"` genera una textura de 4096 px; `"Quality"`, de 8192 px (predeterminado: `"Quality"`).| COMBO| Sí| `"Flash"`  
`"Quality"`  
`pbr`| Añade un mapa de metalicidad-rugosidad (predeterminado: True).| BOOLEAN| Sí| True o False  
`semilla`| Semilla que controla si el nodo se vuelve a ejecutar; los resultados no son deterministas independientemente de la semilla (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
**Nota:** La entrada debe ser un archivo GLB. El nodo comprueba el formato antes de la carga y rechaza cualquier otro.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`GLB`| El modelo repintado en formato GLB.| FILE3DGLB  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DTextureModelNode/es.md)

* * *

**Source fingerprint (SHA-256):** `50dad7242d6389d6dc99b4fbbb1ec3d750efb3d6d71a279ebe3ea9f7e3fa0cc3`

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Hi3DTextureModelNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Hi3DTextureModelNode)

[Hi3D: Texturizar modelo (multivista)](https://docs.comfy.org/es/built-in-nodes/Hi3DTextureModelMultiViewNode)[ByteDance Seed Audio 1.0](https://docs.comfy.org/es/built-in-nodes/ByteDanceSeedAudio)
