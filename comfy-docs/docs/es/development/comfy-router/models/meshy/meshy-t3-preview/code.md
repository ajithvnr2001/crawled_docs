---
url: https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-t3-preview/code/
title: Usa Meshy T3 Preview con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:34.671213+00:00
---

# Usa Meshy T3 Preview con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-t3-preview/code/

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

# Usa Meshy T3 Preview con Comfy Router

Copiar páginaCopiar página

Llama a meshy/meshy-t3-preview mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `meshy/meshy-t3-preview`, servida por Comfy Router desde Meshy. **Entrada:** Texto · **Salida:** 3D

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP directo. **ID del modelo:** `meshy/meshy-t3-preview` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview`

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
            "meshy/meshy-t3-preview",
            {
                "mode": "preview",
                "prompt": "a red cube",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    const { data } = await comfy.models.run("meshy/meshy-t3-preview", {
      mode: "preview",
      prompt: "a red cube",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recogida del resultado.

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
                "meshy/meshy-t3-preview",
                {
                    "mode": "preview",
                    "prompt": "a red cube",
                },
            )
            print("request_id:", handle.request_id)  # junto con el model ID, es todo lo que necesita otro proceso
    
            # Sondea hasta que la solicitud se completa, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga útil propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    const handle = await comfy.models.submit("meshy/meshy-t3-preview", {
      mode: "preview",
      prompt: "a red cube",
    });
    console.log("requestId:", handle.requestId); // junto con el model ID, es todo lo que necesita otro proceso
    
    // Sondea hasta que la solicitud se completa, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Enviar. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    
    # 2. Sondear hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoger. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

add_low_poly

boolean

predeterminado:"false"

No es compatible con meshy-t3-preview, que solo acepta `false`. El modelo low-poly requiere ai_model meshy-7.5 o latest.Valores posibles: `false`

geometry_resolution

string

predeterminado:"\"standard\""

Resolución de geometría de la malla generada. meshy-t3-preview solo admite `standard`.Valores posibles: `standard`

mode

string

meshy-t3-preview solo acepta `preview`. Omite `mode` para enviar el cuerpo de una sola llamada.Valores posibles: `preview`

target_polycount

integer

Cantidad objetivo de caras. Una malla de cuadriláteros admite de 100 a 15,000 (valor predeterminado 7,500). Una malla de triángulos admite de 100 a 30,000 (valor predeterminado 15,000).Alcance: `100` a `30000`

topology

string

predeterminado:"\"quad\""

Topología de la malla generada. meshy-t3-preview entrega cuadriláteros de forma predeterminada. Envía `triangle` para triángulos.Valores posibles: `quad`, `triangle`

ultra_mode

boolean

predeterminado:"false"

No es compatible con meshy-t3-preview, que solo acepta `false`.Valores posibles: `false`

Generado a partir del esquema que Router expone en `GET /v2/models/meshy/meshy-t3-preview/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

consumed_credits

integer

Créditos de Meshy que usó la tarea. 0 para una tarea fallida. Null si Meshy aún no pudo leer el cargo.

created_at

integer

Marca de tiempo de cuándo se creó la tarea, en milisegundos.Formato: `int64`

expires_at

integer

Marca de tiempo de cuándo vence el resultado de la tarea, en milisegundos. Null si no ha finalizado.Formato: `int64`

finished_at

integer

Marca de tiempo de cuándo finalizó la tarea, en milisegundos. Null si no ha finalizado.Formato: `int64`

id

string

requerido

Identificador único de la tarea.

input

object

La entrada de la tarea, tal como Meshy la devuelve.

output

object

El resultado de la tarea. Null hasta que la tarea se completa con éxito. Los campos que se establecen dependen del tipo de tarea. Un campo que la tarea no produjo es null.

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

URL descargable del armature de correr en formato GLB.

output.basic_animations.running_fbx_url

string

URL descargable de la animación de correr en formato FBX.

output.basic_animations.running_glb_url

string

URL descargable de la animación de correr en formato GLB.

output.basic_animations.walking_armature_glb_url

string

URL descargable del armature de caminar en formato GLB.

output.basic_animations.walking_fbx_url

string

URL descargable de la animación de caminar en formato FBX.

output.basic_animations.walking_glb_url

string

URL descargable de la animación de caminar en formato GLB.

output.depth_map_url

string

URL descargable de la imagen del mapa de profundidad. Solo Relief.

output.duration_ms

integer

La duración del video de entrada en milisegundos, según la midió Meshy al crear la tarea. Solo Video to Motion.

output.low_poly

object

El modelo low-poly horneado que devuelve una tarea cuando la solicitud establece add_low_poly en true. Envía su id como input_task_id a Retexture para agregar color.

output.low_poly.id

string

Id de la tarea del modelo low-poly. Null cuando el estado es FAILED.

output.low_poly.model_urls

object

URL descargables de los archivos del modelo low-poly. glb siempre está presente; fbx y usdz aparecen cuando low_poly_target_formats los solicita.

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

SUCCEEDED o FAILED. En FAILED la tarea principal sigue completándose con éxito y Meshy reembolsa los créditos del low-poly.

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

URL descargable del archivo FBX del postprocesamiento change_fps. Solo animación.

output.processed_armature_fbx_url

string

URL descargable del archivo FBX del armature del postprocesamiento extract_armature. Solo animación.

output.processed_usdz_url

string

URL descargable del archivo USDZ del postprocesamiento fbx2usdz. Solo animación.

output.rigged_character_fbx_url

string

URL descargable del personaje con rig en formato FBX. Solo rigging.

output.rigged_character_glb_url

string

URL descargable del personaje con rig en formato GLB. Solo rigging.

output.target_polycount

integer

El recuento de polígonos de un modelo Smart Topology.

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

URL descargable de la vista previa de imagen del frente.

output.thumbnail_urls.left

string

URL descargable de la vista previa de imagen de la izquierda.

output.thumbnail_urls.right

string

URL descargable de la vista previa de imagen de la derecha.

preceding_tasks

integer

El número de tareas precedentes. Solo es significativo cuando el estado es PENDING.

progress

integer

Progreso de la tarea. 0 si no ha comenzado, 100 cuando se completó con éxito.

started_at

integer

Marca de tiempo de cuándo se inició la tarea, en milisegundos. Nulo si no ha comenzado.Formato: `int64`

status

string

requerido

Valores posibles: `SUCCEEDED`

task_error

object

El motivo por el que falló una tarea. Nulo a menos que el estado sea FAILED.

task_error.code

string

Código de error.

task_error.doc_url

string

Un enlace a la documentación del error.

task_error.message

string

Mensaje de error detallado.

task_error.type

string

Tipo de error.

type

string

Tipo de tarea, como model-edit.

## Ejemplos

### Entrada
    
    
    {
      "mode": "preview",
      "prompt": "a red cube"
    }
    

### Salida
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": null,
      "finished_at": 1796421719000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "output": {
        "low_poly": null,
        "model_urls": {
          "fbx": "https://example.invalid/meshy/text-to-3d/model.fbx",
          "glb": "https://example.invalid/meshy/text-to-3d/model.glb",
          "mtl": "https://example.invalid/meshy/text-to-3d/model.mtl",
          "obj": "https://example.invalid/meshy/text-to-3d/model.obj",
          "stl": "https://example.invalid/meshy/text-to-3d/model.stl",
          "usdz": "https://example.invalid/meshy/text-to-3d/model.usdz"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/text-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "text-to-3d-preview"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/meshy/meshy-t3-preview/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/meshy/meshy-t3-preview/code)

[Meshy T3 Preview Image To 3D](https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code)[Model Edit](https://docs.comfy.org/es/development/comfy-router/models/meshy/model-edit/code)
