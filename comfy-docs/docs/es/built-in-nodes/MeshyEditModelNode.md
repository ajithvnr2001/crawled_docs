---
url: https://docs.comfy.org/es/built-in-nodes/MeshyEditModelNode/
title: Meshy: Editar modelo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.840815+00:00
---

# Meshy: Editar modelo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/MeshyEditModelNode/

Meshy

# Meshy: Editar modelo - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Meshy: Edit Model remodela un modelo Meshy sin textura a partir de un prompt de una frase, usando la API de Meshy.

Copiar páginaCopiar página

El nodo Meshy: Edit Model remodela un modelo Meshy sin textura a partir de un prompt de una frase, usando la API de Meshy. El resultado es un nuevo GLB sin textura de alta poligonización que el nodo Texture Model puede texturizar tal cual.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`meshy_task_id`| ID de tarea de un modelo Meshy sin textura: Text to Model, Image o Multi-Image to Model con la textura desactivada, o una edición anterior. Se rechazan los modelos con textura, Smart Topology y de baja poligonización. Vincula este parámetro o `model_3d`.| MESHY_TASK_ID, STRING| No| N/A  
`model_3d`| Un archivo GLB sin textura y hermético para editar en lugar de un ID de tarea; Meshy rechaza archivos con textura y archivos con huecos. Vincula este parámetro o `meshy_task_id`.| FILE3DGLB, FILE3DFBX, FILE3DOBJ, FILE3DSTL, FILE3DUSDZ, FILE3DANY| No| N/A  
`reference_images`| Hasta 5 imágenes que muestran cómo debería verse el cambio. Ranura ampliable: conecta imágenes a `image_1` hasta `image_5`.| AUTOGROW| No| Hasta 5 imágenes  
`prompt`| Una frase que describe un cambio de forma: añadir, eliminar, ampliar o remodelar una parte. El modelo completo puede cambiar. Para color o material, usa Texture Model.| STRING| Sí| 1 a 600 caracteres  
`semilla`| No se envía a Meshy. Cámbialo para ejecutar la edición de nuevo con las mismas entradas (predeterminado: 42).| INT| Sí| 0 a 2147483647  
  
**Nota:** Vincula exactamente uno de `meshy_task_id` y `model_3d`. `model_3d` solo acepta archivos GLB. Las imágenes de referencia pueden procesarse por lotes; el número total de fotogramas cuenta para el límite de 5.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`meshy_task_id`| ID de tarea del modelo editado, para nodos Meshy posteriores.| MESHY_TASK_ID, STRING  
`GLB`| GLB sin textura de alta poligonización. Texture Model lo toma tal cual; supera el límite de rigging, por lo que Rig Model lo rechaza.| FILE3DGLB  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyEditModelNode/es.md)

* * *

**Source fingerprint (SHA-256):** `abcdf95c0dfbfed13bad5b789db900b01efe46cbc0118b25ce3e09179f3c8abf`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/MeshyEditModelNode.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/MeshyEditModelNode)

[Meshy: Animar modelo](https://docs.comfy.org/es/built-in-nodes/MeshyAnimateModelNode)[Meshy: Imagen a modelo](https://docs.comfy.org/es/built-in-nodes/MeshyImageToModelNode)
