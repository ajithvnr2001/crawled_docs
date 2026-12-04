---
url: https://docs.comfy.org/es/built-in-nodes/TencentHunyuan3D36TextToModelNode/
title: TencentHunyuan3D36TextToModelNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:58.758651+00:00
---

# TencentHunyuan3D36TextToModelNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/TencentHunyuan3D36TextToModelNode/

3d

# TencentHunyuan3D36TextToModelNode - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

Genera un modelo 3D con textura a partir de un prompt de texto con Hunyuan3D 3.6 (Hy3D 3.6).

Copiar páginaCopiar página

Genera un modelo 3D con textura a partir de un prompt de texto con Hunyuan3D 3.6 (Hy3D 3.6). Elige un estilo y un presupuesto de caras, y opcionalmente devuelve una malla de solo geometría sin textura.

## Entradas

### Entradas comunes

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`prompt`| Descripción de texto del modelo a generar. Hasta 1024 caracteres.| STRING| Sí| 1 a 1024 caracteres  
`style`| Estilo del modelo generado. `qinghuaci` es porcelana azul y blanca. (predeterminado: `"none"`)| COMBO| Sí| `"none"`  
`"cartoon"`  
`"china_style"`  
`"cyberpunk"`  
`"qinghuaci"`  
`"sculpture"`  
`face_count`| Cantidad aproximada de caras objetivo; el resultado puede variar. (predeterminado: 500000)| INT| Sí| 1000 a 2000000  
`generate_type`| Qué genera el nodo. `"Geometry"` devuelve una malla sin textura solo como GLB.| DYNAMIC_COMBO| Sí| `"Normal"`  
`"Geometry"`  
`seed`| La semilla controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla. (predeterminado: 42)| INT| Sí| 0 a 2147483647  
  
### Entradas de “Normal”

Estas entradas aparecen cuando `generate_type` se establece en `"Normal"`.

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`texture_resolution`| Resolución de las texturas generadas. (predeterminado: `"4k"`)| COMBO| Sí| `"2k"`  
`"4k"`  
`"8k"`  
`pbr`| Generar mapas de materiales de renderizado basado en física. (predeterminado: False)| BOOLEAN| Sí| True  
False  
`bake_lighting`| Hornear la iluminación y las sombras en la textura. Desactivado mantiene colores base planos que se vuelven a iluminar correctamente en aplicaciones 3D. (predeterminado: False)| BOOLEAN| Sí| True  
False  
  
**Restricciones:**

  * El prompt debe contener al menos 1 carácter y como máximo 1024 caracteres.
  * `face_count` es solo un objetivo aproximado; la malla devuelta puede tener una cantidad de caras diferente.
  * Con `generate_type` establecido en `"Geometry"`, solo se rellena la salida GLB; las salidas OBJ y de textura permanecen vacías.



## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`GLB`| El modelo generado en formato GLB.| FILE3DGLB  
`OBJ`| El modelo generado en formato OBJ. Las texturas llegan a través de las salidas de textura separadas, y la salida está vacía para ejecuciones de solo geometría.| FILE3DOBJ  
`texture_image`| La textura de color base.| IMAGE  
`metallic`| El mapa metálico. Vacío para ejecuciones de solo geometría; una imagen negra de 1x1 cuando un resultado OBJ no tiene mapa metálico.| IMAGE  
`normal`| El mapa de normales. Vacío para ejecuciones de solo geometría; una imagen negra de 1x1 cuando un resultado OBJ no tiene mapa de normales.| IMAGE  
`roughness`| El mapa de rugosidad. Vacío para ejecuciones de solo geometría; una imagen negra de 1x1 cuando un resultado OBJ no tiene mapa de rugosidad.| IMAGE  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TencentHunyuan3D36TextToModelNode/es.md)

* * *

**Source fingerprint (SHA-256):** `491a89d621e01e1e7bbb3d3eeb68b4a92e97576878c67bebd572451c8efca081`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/TencentHunyuan3D36TextToModelNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/TencentHunyuan3D36TextToModelNode)

[TencentHunyuan3D36ImageToModelNode](https://docs.comfy.org/es/built-in-nodes/TencentHunyuan3D36ImageToModelNode)[ByteDance Seed Audio 1.0](https://docs.comfy.org/es/built-in-nodes/ByteDanceSeedAudio)
