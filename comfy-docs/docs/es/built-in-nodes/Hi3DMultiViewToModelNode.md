---
url: https://docs.comfy.org/es/built-in-nodes/Hi3DMultiViewToModelNode/
title: Hi3D: De multivista a modelo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:28.519052+00:00
---

# Hi3D: De multivista a modelo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Hi3DMultiViewToModelNode/

3d

# Hi3D: De multivista a modelo - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Construye un modelo 3D a partir de una vista frontal y, opcionalmente, vistas trasera, izquierda y derecha con Hi3D v3.0.

Copiar páginaCopiar página

Construye un modelo 3D a partir de una vista frontal y, opcionalmente, vistas trasera, izquierda y derecha con Hi3D v3.0. Los ángulos adicionales completan las superficies que una sola imagen no puede mostrar. Los niveles Quality y Master establecen cuántas caras tendrá la malla final, y el resultado es un único archivo GLB o STL.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`frontal`| Vista frontal del objeto. Obligatoria.| IMAGE| Sí| Imagen única  
`trasera`| Vista trasera opcional del objeto.| IMAGE| No| Imagen única  
`izquierda`| Vista opcional del lado izquierdo del objeto.| IMAGE| No| Imagen única  
`derecha`| Vista opcional del lado derecho del objeto.| IMAGE| No| Imagen única  
`modelo`| Nivel de calidad. `"Quality"` permite configurar `face_count` hasta 2.000.000 de caras; `"Master"`, hasta 5.000.000. Al seleccionar un nivel se muestran sus entradas `texture`, `face_count`, `remove_background`, `format` y `seed`.| DYNAMIC_COMBO| Sí| `"Quality"`  
`"Master"`  
  
### Entradas de Quality

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`texture`| `"geometry only"` omite el texturizado, `"texture"` añade el mapa de color y `"texture + PBR"` añade un mapa de metallicidad-rugosidad (predeterminado: `"texture + PBR"`).| COMBO| Sí| `"geometry only"`  
`"texture"`  
`"texture + PBR"`  
`face_count`| Número de caras de la malla generada (predeterminado: 2000000).| INT| Sí| 100000 a 2000000 (paso 10000)  
`remove_background`| Recorta el sujeto del fondo (predeterminado: True). Desactívalo para construir toda la escena, incluido el fondo.| BOOLEAN| Sí| True o False  
`format`| Formato del archivo de salida (predeterminado: `"GLB"`). STL no tiene textura.| COMBO| Sí| `"GLB"`  
`"STL"`  
`seed`| Semilla que controla si el nodo se vuelve a ejecutar; los resultados no son deterministas independientemente de la semilla (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
### Entradas de Master

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`texture`| `"geometry only"` omite el texturizado, `"texture"` añade el mapa de color y `"texture + PBR"` añade un mapa de metallicidad-rugosidad (predeterminado: `"texture + PBR"`).| COMBO| Sí| `"geometry only"`  
`"texture"`  
`"texture + PBR"`  
`face_count`| Número de caras de la malla generada (predeterminado: 5000000).| INT| Sí| 100000 a 5000000 (paso 10000)  
`remove_background`| Recorta el sujeto del fondo (predeterminado: True). Desactívalo para construir toda la escena, incluido el fondo.| BOOLEAN| Sí| True o False  
`format`| Formato del archivo de salida (predeterminado: `"GLB"`). STL no tiene textura.| COMBO| Sí| `"GLB"`  
`"STL"`  
`seed`| Semilla que controla si el nodo se vuelve a ejecutar; los resultados no son deterministas independientemente de la semilla (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
**Nota:** Solo `front` es obligatorio. Conecta cualquier combinación de `back`, `left` y `right`, o déjalos vacíos.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`model_3d`| El modelo 3D generado en el formato seleccionado.| FILE3D  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DMultiViewToModelNode/es.md)

* * *

**Source fingerprint (SHA-256):** `76ffb4b80bd3c47e7d32a3a59c10f284ed756083342115194097bae93a459cd5`

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Hi3DMultiViewToModelNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Hi3DMultiViewToModelNode)

[Hi3D: Imagen a relieve](https://docs.comfy.org/es/built-in-nodes/Hi3DImageToReliefNode)[Hi3D: Modelo multicolor](https://docs.comfy.org/es/built-in-nodes/Hi3DMulticolorModelNode)
