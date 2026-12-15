---
url: https://docs.comfy.org/es/development/comfy-router/models/meshy/video-to-motion/code/
title: Usar Video To Motion con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:57.016421+00:00
---

# Usar Video To Motion con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/meshy/video-to-motion/code/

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

# Usar Video To Motion con Comfy Router

Copiar páginaCopiar página

Llama a meshy/video-to-motion desde Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `meshy/video-to-motion`, servida por Comfy Router de Meshy. **Entrada:** video · **Salida:** 3D

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP sin procesar. **ID del modelo:** `meshy/video-to-motion` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/video-to-motion`

  * Esperar el resultado

  * Encolar y recoger más tarde




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Lee COMFY_API_KEY del entorno.
    # El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    with Comfy() as client:
        result = client.models.run(
            "meshy/video-to-motion",
            {
                "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/video-to-motion \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/meshy/video-to-motion/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y puedes recoger el resultado cuando esté listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recogida.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Lee COMFY_API_KEY del entorno.
    # Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/video-to-motion",
                {
                    "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Sondea hasta que la solicitud finalice, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga útil del propio proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló genera aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Sondea hasta que la solicitud finalice, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    
    # 2. Sondea hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras todavía se ejecuta.
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

video_url

string

requerido

Una URL pública http o https del video, o un data URI de este. Meshy cobra 5 créditos por segundo de video, redondeado al crédito más cercano.

Generado a partir del esquema que Router sirve en `GET /v2/models/meshy/video-to-motion/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

consumed_credits

integer

Créditos de Meshy que usó la tarea. 0 si la tarea falló. Null si Meshy aún no pudo leer el cargo.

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

El resultado de la tarea. Null hasta que la tarea se completa con éxito. Qué campos se establecen depende del tipo de tarea. Un campo que la tarea no produjo es null.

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

URL descargable del armature de carrera en formato GLB.

output.basic_animations.running_fbx_url

string

URL descargable de la animación de carrera en formato FBX.

output.basic_animations.running_glb_url

string

URL descargable de la animación de carrera en formato GLB.

output.basic_animations.walking_armature_glb_url

string

URL descargable del armature de caminata en formato GLB.

output.basic_animations.walking_fbx_url

string

URL descargable de la animación de caminata en formato FBX.

output.basic_animations.walking_glb_url

string

URL descargable de la animación de caminata en formato GLB.

output.depth_map_url

string

URL descargable de la imagen de mapa de profundidad. Solo Relief.

output.duration_ms

integer

La duración del video de entrada en milisegundos, tal como la midió Meshy al crear la tarea. Solo Video to Motion.

output.low_poly

object

El modelo low-poly horneado que devuelve una tarea cuando la solicitud estableció add_low_poly en true. Envía su id como input_task_id a Retexture para agregar color.

output.low_poly.id

string

Id de tarea del modelo low-poly. Null cuando el estado es FAILED.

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

SUCCEEDED o FAILED. Si es FAILED, la tarea principal aún tiene éxito y Meshy reembolsa los créditos del low-poly.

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

URL descargables de los archivos del modelo, una por cada formato que produjo la tarea. Model Edit entrega un GLB sin textura. Relief puede entregar un objeto vacío cuando solo produjo un mapa de profundidad.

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

URL descargable del archivo de material MTL de un OBJ con textura.

output.model_urls.obj

string

URL descargable del archivo OBJ.

output.model_urls.pre_remeshed_glb

string

URL descargable del archivo GLB de antes del paso de remesh, cuando save_pre_remeshed_model era true.

output.model_urls.stl

string

URL descargable del archivo STL.

output.model_urls.usdz

string

URL descargable del archivo USDZ.

output.motion_format

string

El formato del clip de movimiento, siempre glb. Solo Video to Motion.

output.motion_url

string

URL descargable del clip de movimiento GLB, a 30 fotogramas por segundo. Solo para Video to Motion.

output.processed_animation_fps_fbx_url

string

URL descargable del archivo FBX del posproceso change_fps. Solo para Animation.

output.processed_armature_fbx_url

string

URL descargable del archivo FBX del armature del posproceso extract_armature. Solo para Animation.

output.processed_usdz_url

string

URL descargable del archivo USDZ del posproceso fbx2usdz. Solo para Animation.

output.rigged_character_fbx_url

string

URL descargable del personaje con rigging en formato FBX. Solo para Rigging.

output.rigged_character_glb_url

string

URL descargable del personaje con rigging en formato GLB. Solo para Rigging.

output.target_polycount

integer

El recuento de polígonos de un modelo de Smart Topology.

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

URL descargable del mapa de metalicidad.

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

La cantidad de tareas anteriores. Solo tiene sentido cuando el estado es PENDING.

progress

integer

Progreso de la tarea. 0 si no ha comenzado, 100 cuando finaliza correctamente.

started_at

integer

Marca de tiempo de inicio de la tarea, en milisegundos. Nula si no ha comenzado.Formato: `int64`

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

Tipo de tarea, por ejemplo model-edit.

## Ejemplos

### Entrada
    
    
    {
      "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4"
    }
    

### Salida
    
    
    {
      "consumed_credits": 21,
      "created_at": 1796421600000,
      "expires_at": 1796680890000,
      "finished_at": 1796421690000,
      "id": "019ae4c1-7d2a-7b10-8c4e-5a9f3d2b6e18",
      "output": {
        "duration_ms": 4200,
        "motion_format": "glb",
        "motion_url": "https://example.invalid/meshy/video-to-motion/motion.glb"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "video-to-motion"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/meshy/video-to-motion/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/meshy/video-to-motion/code)

[Rigging](https://docs.comfy.org/es/development/comfy-router/models/meshy/rigging/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/es/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
