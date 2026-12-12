---
url: https://docs.comfy.org/es/development/comfy-router/models/meshy/model-edit/code/
title: Usa Model Edit con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:23.177743+00:00
---

# Usa Model Edit con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/meshy/model-edit/code/

## En esta página

Volver arriba

  * Inicio rápido
  * Esquema
    * Entrada
    * Salida
  * Ejemplos
    * Entrada
    * Salida
  * Antes de lanzar



Meshy

# Usa Model Edit con Comfy Router

Copiar páginaCopiar página

Llama a meshy/model-edit con Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve el Router.

Copiar páginaCopiar página

Referencia de API para `meshy/model-edit`, que Comfy Router ofrece desde Meshy. **Entrada:** Texto, Imagen, 3D · **Salida:** 3D

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `meshy/model-edit` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/model-edit`

  * Esperar el resultado

  * Encolar y recoger más tarde




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Lee COMFY_API_KEY del entorno.
    # El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    with Comfy() as client:
        result = client.models.run(
            "meshy/model-edit",
            {
                "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                "prompt": "Make the cube taller.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    const { data } = await comfy.models.run("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/model-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/meshy/model-edit/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/development/comfy-router/queue) explica el estado, la cancelación y la recogida.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Lee COMFY_API_KEY del entorno.
    # Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/model-edit",
                {
                    "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                    "prompt": "Make the cube taller.",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Consulta el estado hasta que la solicitud se complete, esperando el Retry-After que indique el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # El payload propio del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló genera aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    const handle = await comfy.models.submit("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta el estado hasta que la solicitud se complete, esperando el Retry-After que indique el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    
    # 2. Consulta el estado hasta que sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras aún se está ejecutando.
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

input_task_id

string

El ID de una tarea de Meshy exitosa y sin texturas, como una tarea de vista previa de Text to 3D, una tarea de Image to 3D con should_texture en false, una tarea de Remesh o una tarea de Model Edit anterior. Requerido si no se proporciona model_url.

model_url

string

Una URL pública cuya ruta termine en .glb (máximo 400 MB) o un data URI de un GLB (máximo 100 MB). El modelo debe estar sin texturas y ser hermético (watertight), sin compresión Draco. Requerido si no se proporciona input_task_id.

prompt

string

requerido

Una oración que describa el cambio, de máximo 600 caracteres.

reference_image_urls

string[]

Hasta 5 imágenes de referencia, cada una como URL pública o data URI de una imagen PNG, JPEG o WebP de máximo 20 MB.

selection_face_indices

integer[]

Los índices de las caras a editar. Omítelo para editar todo el modelo.

Generado a partir del esquema que Router sirve en `GET /v2/models/meshy/model-edit/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

consumed_credits

integer

Créditos de Meshy que usó la tarea. 0 si la tarea falló. Null si Meshy todavía no pudo leer el cargo.

created_at

integer

Marca de tiempo de cuándo se creó la tarea, en milisegundos.Formato: `int64`

expires_at

integer

Marca de tiempo de cuándo expira el resultado de la tarea, en milisegundos. Null si no ha finalizado.Formato: `int64`

finished_at

integer

Marca de tiempo de cuándo finalizó la tarea, en milisegundos. Null si no ha finalizado.Formato: `int64`

id

string

requerido

Identificador único de la tarea.

input

object

La entrada de la tarea, tal como la devuelve Meshy.

output

object

El resultado de la tarea. Null hasta que la tarea se complete correctamente. Los campos que se establecen dependen del tipo de tarea. Un campo que la tarea no produjo es null.

output.alpha_thumbnail_url

string

URL descargable de la vista previa de imagen con fondo transparente. Solo Text to 3D.

output.animation_fbx_url

string

URL descargable de la animación en formato FBX. Solo Animation.

output.animation_glb_url

string

URL descargable de la animación en formato GLB. Solo Animation.

output.basic_animations

object

Las animaciones de caminar y correr que Meshy agrega a un personaje con rig.

output.basic_animations.running_armature_glb_url

string

URL descargable de la armature de correr en formato GLB.

output.basic_animations.running_fbx_url

string

URL descargable de la animación de correr en formato FBX.

output.basic_animations.running_glb_url

string

URL descargable de la animación de correr en formato GLB.

output.basic_animations.walking_armature_glb_url

string

URL descargable de la armature de caminar en formato GLB.

output.basic_animations.walking_fbx_url

string

URL descargable de la animación de caminar en formato FBX.

output.basic_animations.walking_glb_url

string

URL descargable de la animación de caminar en formato GLB.

output.depth_map_url

string

URL descargable de la imagen del mapa de profundidad. Solo Relief.

output.low_poly

object

El modelo low-poly horneado que devuelve una tarea cuando la solicitud establece add_low_poly en true. Envía su id como input_task_id a Retexture para agregar color.

output.low_poly.id

string

Id de la tarea del modelo low-poly. Null cuando el estado es FAILED.

output.low_poly.model_urls

object

URL descargables de los archivos del modelo low-poly. glb siempre está presente; fbx y usdz aparecen cuando low_poly_target_formats los solicitó.

output.low_poly.model_urls.fbx

string

URL descargable del archivo FBX.

output.low_poly.model_urls.glb

string

URL descargable del archivo GLB.

output.low_poly.model_urls.usdz

string

URL descargable del archivo USDZ.

output.low_poly.status

string

SUCCEEDED o FAILED. Con FAILED, la tarea principal sigue completándose correctamente y Meshy reembolsa los créditos del low-poly.

output.low_poly.task_error

object

Objeto de error que contiene el mensaje de error si la tarea falló.

output.low_poly.task_error.message

string

Mensaje de error detallado.

output.low_poly.thumbnail_url

string

URL descargable de la vista previa de imagen sin textura del modelo low-poly.

output.model_urls

object

URL descargables de los archivos del modelo, una por cada formato que produjo la tarea. Model Edit entrega un único GLB sin textura. Relief puede entregar un objeto vacío cuando solo produjo un mapa de profundidad.

output.model_urls.3mf

string

URL descargable del archivo 3MF.

output.model_urls.blend

string

URL descargable del archivo de Blender. Solo Remesh.

output.model_urls.fbx

string

URL descargable del archivo FBX.

output.model_urls.glb

string

URL descargable del archivo GLB.

output.model_urls.mtl

string

URL descargable del archivo de materiales MTL de un OBJ con textura.

output.model_urls.obj

string

URL descargable del archivo OBJ.

output.model_urls.pre_remeshed_glb

string

URL descargable del archivo GLB previo al paso de remesh, cuando save_pre_remeshed_model era true.

output.model_urls.stl

string

URL descargable del archivo STL.

output.model_urls.usdz

string

URL descargable del archivo USDZ.

output.processed_animation_fps_fbx_url

string

URL descargable del archivo FBX del posprocesamiento change_fps. Solo Animation.

output.processed_armature_fbx_url

string

URL descargable del archivo FBX de la armadura del posprocesamiento extract_armature. Solo animación.

output.processed_usdz_url

string

URL descargable del archivo USDZ del posprocesamiento fbx2usdz. Solo animación.

output.rigged_character_fbx_url

string

URL descargable del personaje con rigging en formato FBX. Solo rigging.

output.rigged_character_glb_url

string

URL descargable del personaje con rigging en formato GLB. Solo rigging.

output.target_polycount

integer

El conteo de polígonos de un modelo de Smart Topology.

output.texture_urls

object[]

Los mapas de textura del modelo. Vacío cuando la tarea no generó texturas.

output.texture_urls[].base_color

string

URL descargable del mapa de color base.

output.texture_urls[].emission

string

URL descargable del mapa de emisión.

output.texture_urls[].metallic

string

URL descargable del mapa metálico.

output.texture_urls[].metallic_roughness

string

URL descargable del mapa combinado de metalicidad y rugosidad.

output.texture_urls[].normal

string

URL descargable del mapa de normales.

output.texture_urls[].roughness

string

URL descargable del mapa de rugosidad.

output.thumbnail_url

string

URL descargable de la vista previa de imagen.

output.thumbnail_urls

object

Vistas previas de imagen desde cuatro lados, cuando multi_view_thumbnails era verdadero.

output.thumbnail_urls.back

string

URL descargable de la vista previa de imagen trasera.

output.thumbnail_urls.front

string

URL descargable de la vista previa de imagen frontal.

output.thumbnail_urls.left

string

URL descargable de la vista previa de imagen izquierda.

output.thumbnail_urls.right

string

URL descargable de la vista previa de imagen derecha.

preceding_tasks

integer

La cantidad de tareas precedentes. Solo es significativa cuando el estado es PENDING.

progress

integer

Progreso de la tarea. 0 si no ha comenzado, 100 cuando tuvo éxito.

started_at

integer

Marca de tiempo de cuándo se inició la tarea, en milisegundos. Nulo si no se inició.Formato: `int64`

status

string

requerido

Valores posibles: `SUCCEEDED`

task_error

object

El motivo por el que falló una tarea. Nulo a menos que el estado sea FAILED.

task_error.code

string

El código de error.

task_error.doc_url

string

Un enlace a la documentación del error.

task_error.message

string

Mensaje de error detallado.

task_error.type

string

El tipo de error.

type

string

Tipo de la tarea, como model-edit.

## Ejemplos

### Entrada
    
    
    {
      "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "prompt": "Make the cube taller."
    }
    

### Salida
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": 1796680872000,
      "finished_at": 1796421672000,
      "id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "output": {
        "model_urls": {
          "glb": "https://example.invalid/meshy/model-edit/model.glb"
        },
        "thumbnail_url": "https://example.invalid/meshy/model-edit/preview.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "model-edit"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/meshy/model-edit/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/meshy/model-edit/code)

[Meshy N1](https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-n1/code)[Relief](https://docs.comfy.org/es/development/comfy-router/models/meshy/relief/code)
