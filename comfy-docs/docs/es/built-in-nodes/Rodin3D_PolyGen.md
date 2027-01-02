---
url: https://docs.comfy.org/es/built-in-nodes/Rodin3D_PolyGen/
title: Rodin 3D inteligente de baja poligonizaci\u00f3n - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.995616+00:00
---

# Rodin 3D inteligente de baja poligonización - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/Rodin3D_PolyGen/

Rodin

# Rodin 3D inteligente de baja poligonización - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Rodin 3D Smart Low-Poly crea un modelo low-poly limpio a partir de imágenes, un prompt de texto, una tarea de Rodin o un modelo 3D existente

Copiar páginaCopiar página

El nodo Rodin 3D Smart Low-Poly crea un modelo low-poly limpio a partir de imágenes, un prompt de texto, una tarea de Rodin o un modelo 3D existente, mediante la API de Rodin. Elige el número de caras y el modo de malla, y el resultado se puede texturizar en la misma llamada.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`fuente`| De qué construir el modelo low-poly.| DYNAMIC_COMBO| Sí| `"images"`  
`"text"`  
`"Rodin task"`  
`"3D model"`  
`semilla`| No se envía a Rodin. Cámbielo para ejecutar de nuevo con las mismas entradas (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
Cada opción de origen muestra sus propias entradas de origen además de la configuración low-poly para ese origen, que se indica a continuación.

### Entradas de imágenes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`images`| 1-5 vistas del mismo objeto. Ranura ampliable: conecte imágenes a `image_1` hasta `image_5`.| AUTOGROW| Sí| 1 a 5 imágenes  
`face_count`| Número aproximado de triángulos; un quad cuenta como dos. NGon suele devolver menos (predeterminado: 4000).| INT| Sí| 200 a 10000  
`mesh_mode`| Los archivos glb y stl siempre almacenan triángulos; use fbx u obj para conservar quads y n-gons (predeterminado: `"Quad"`).| COMBO| Sí| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj y stl se obtienen sin texturas (predeterminado: `"glb"`).| COMBO| Sí| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None devuelve solo la geometría e ignora la configuración de textura (predeterminado: `"PBR"`).| COMBO| Sí| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Nivel de detalle de la textura (predeterminado: `"medium"`).| COMBO| Sí| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Tamaño de la textura: 2K para Basic y 4K para High, o 6K y 12K con texture_mode extreme-high (predeterminado: `"Basic"`).| COMBO| Sí| `"Basic"`  
`"High"`  
`uhd_texture`| Mejora la nitidez del detalle fino de la textura y duplica el tamaño de la textura de color base, excepto con texture_mode extreme-high. Déjelo desactivado si el resultado muestra artefactos (predeterminado: False).| BOOLEAN| Sí| False  
True  
  
### Entradas de texto

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`prompt`| Descripción textual del modelo (predeterminado: vacío).| STRING| Sí| 1 a 1024 caracteres  
`face_count`| Número aproximado de triángulos; un quad cuenta como dos. NGon suele devolver menos (predeterminado: 4000).| INT| Sí| 200 a 10000  
`mesh_mode`| Los archivos glb y stl siempre almacenan triángulos; use fbx u obj para conservar quads y n-gons (predeterminado: `"Quad"`).| COMBO| Sí| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj y stl se obtienen sin texturas (predeterminado: `"glb"`).| COMBO| Sí| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None devuelve solo la geometría e ignora la configuración de textura (predeterminado: `"PBR"`).| COMBO| Sí| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Nivel de detalle de la textura (predeterminado: `"medium"`).| COMBO| Sí| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Tamaño de la textura: 2K para Basic y 4K para High, o 6K y 12K con texture_mode extreme-high (predeterminado: `"Basic"`).| COMBO| Sí| `"Basic"`  
`"High"`  
`uhd_texture`| Mejora la nitidez del detalle fino de la textura y duplica el tamaño de la textura de color base, excepto con texture_mode extreme-high. Déjelo desactivado si el resultado muestra artefactos (predeterminado: False).| BOOLEAN| Sí| False  
True  
  
### Entradas de tarea de Rodin

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`rodin_task_id`| ID de tarea de un nodo Rodin Gen-2.5. Las texturas se vuelven a crear a partir de las imágenes o el prompt de esa tarea.| RODIN_TASK_ID, STRING| Sí| N/D  
`face_count`| Número aproximado de triángulos; un quad cuenta como dos. NGon suele devolver menos (predeterminado: 4000).| INT| Sí| 200 a 10000  
`mesh_mode`| Los archivos glb y stl siempre almacenan triángulos; use fbx u obj para conservar quads y n-gons (predeterminado: `"Quad"`).| COMBO| Sí| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj y stl se obtienen sin texturas (predeterminado: `"glb"`).| COMBO| Sí| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None devuelve solo la geometría e ignora la configuración de textura (predeterminado: `"PBR"`).| COMBO| Sí| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Nivel de detalle de la textura (predeterminado: `"medium"`).| COMBO| Sí| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Tamaño de la textura: 2K para Basic y 4K para High, o 6K y 12K con texture_mode extreme-high (predeterminado: `"Basic"`).| COMBO| Sí| `"Basic"`  
`"High"`  
`uhd_texture`| Mejora la nitidez del detalle fino de la textura y duplica el tamaño de la textura de color base, excepto con texture_mode extreme-high. Déjelo desactivado si el resultado muestra artefactos (predeterminado: False).| BOOLEAN| Sí| False  
True  
  
### Entradas de modelo 3D

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`model_3d`| Un archivo GLB, FBX, OBJ, STL o USDZ, con +Y hacia arriba, o +Z hacia arriba para STL.| FILE3DGLB, FILE3DFBX, FILE3DOBJ, FILE3DSTL, FILE3DUSDZ, FILE3DANY| Sí| N/D  
`face_count`| Número aproximado de triángulos; un quad cuenta como dos. NGon suele devolver menos (predeterminado: 4000).| INT| Sí| 200 a 10000  
`mesh_mode`| Los archivos glb y stl siempre almacenan triángulos; use fbx u obj para conservar quads y n-gons (predeterminado: `"Quad"`).| COMBO| Sí| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj y stl se obtienen sin texturas (predeterminado: `"glb"`).| COMBO| Sí| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`transfer_texture`| Traslada las texturas propias del modelo a la malla low-poly. Un modelo hecho con material Shaded sale negro; use la opción de origen Rodin task para ello (predeterminado: True).| BOOLEAN| Sí| False  
True  
`resolution`| Tamaño de la textura: 2K para Basic, 4K para High (predeterminado: `"Basic"`).| COMBO| Sí| `"Basic"`  
`"High"`  
  
**Nota:** La opción images acepta como máximo 5 imágenes; una imagen en lote cuenta una vez por fotograma. El prompt de texto debe tener de 1 a 1024 caracteres. `uhd_texture` es una entrada avanzada.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`archivo_de_modelo`| El modelo 3D low-poly generado en el formato de archivo seleccionado.| FILE3DANY  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_PolyGen/es.md)

* * *

**Source fingerprint (SHA-256):** `0b1e11a35fc2ba7cb390d9280c362ad54b2761ae4e51cab782544e76a7c1e9f0`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/Rodin3D_PolyGen.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/Rodin3D_PolyGen)

[Rodin 3D Gen-2.5 - Texto a 3D](https://docs.comfy.org/es/built-in-nodes/Rodin3D_Gen25_Text)[Rodin 3D generar - generar regular](https://docs.comfy.org/es/built-in-nodes/Rodin3D_Regular)
