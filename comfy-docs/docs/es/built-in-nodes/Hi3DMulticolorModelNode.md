---
url: https://docs.comfy.org/es/built-in-nodes/Hi3DMulticolorModelNode/
title: Hi3D: Modelo multicolor - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:28.806014+00:00
---

# Hi3D: Modelo multicolor - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Hi3DMulticolorModelNode/

3d

# Hi3D: Modelo multicolor - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Reduce un modelo texturizado a unos pocos colores planos para impresión 3D multimaterial con Hi3D.

Copiar páginaCopiar página

Reduce un modelo texturizado a unos pocos colores planos para impresión 3D multimaterial con Hi3D. Cada región de color vuelve como su propia malla, de modo que un slicer puede asignarle un filamento.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`model_3d`| Un modelo GLB texturizado.| FILE3D| Sí| GLB  
`colores`| Número de colores planos a conservar; 0 usa tantos colores como necesite el modelo (predeterminado: 4).| INT| Sí| 0 a 8  
`formato`| Formato de archivo de salida. 3MF se abre en slicers; no tiene vista previa (predeterminado: `"GLB"`).| COMBO| Sí| `"GLB"`  
`"3MF"`  
`semilla`| Semilla que controla si el nodo se vuelve a ejecutar; los resultados no son deterministas independientemente de la semilla (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`model_3d`| El modelo recoloreado en el formato seleccionado.| FILE3D  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DMulticolorModelNode/es.md)

* * *

**Source fingerprint (SHA-256):** `6726661a97b5b66d0c8323c0977fb8ca69fc1493e6ea0cfd6405f5c673099988`

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Hi3DMulticolorModelNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Hi3DMulticolorModelNode)

[Hi3D: De multivista a modelo](https://docs.comfy.org/es/built-in-nodes/Hi3DMultiViewToModelNode)[Hi3D: Dividir modelo](https://docs.comfy.org/es/built-in-nodes/Hi3DSplitModelNode)
