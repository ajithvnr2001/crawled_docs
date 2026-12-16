---
url: https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/
title: Usar Meshy T3 Preview Image To 3D con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:34.510054+00:00
---

# Usar Meshy T3 Preview Image To 3D con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/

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

# Usar Meshy T3 Preview Image To 3D con Comfy Router

Copiar páginaCopiar página

Llama a meshy/meshy-t3-preview-image-to-3d mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de la API para `meshy/meshy-t3-preview-image-to-3d`, servida por Comfy Router desde Meshy. **Entrada:** Imagen · **Salida:** 3D

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP directo. **ID del modelo:** `meshy/meshy-t3-preview-image-to-3d` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d`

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
            "meshy/meshy-t3-preview-image-to-3d",
            {
                "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                "should_texture": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    const { data } = await comfy.models.run("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests`. Router responde `201` con un `request_id` en cuanto admite la ejecución, y recoges el resultado cuando está listo, ya sea desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica cómo consultar el estado, cómo cancelar y cómo recoger el resultado.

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
                "meshy/meshy-t3-preview-image-to-3d",
                {
                    "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                    "should_texture": False,
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Consulta hasta que la solicitud finaliza, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # El payload propio del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    const handle = await comfy.models.submit("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta hasta que la solicitud finaliza, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló genera un rechazo aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    
    # 2. Sondea hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo del estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

add_low_poly

boolean

predeterminado:"false"

Entrega también un modelo low-poly horneado en output.low_poly. Requiere ai_model meshy-7.5 o latest.

ai_model

string

El modelo de Meshy. En la ruta de Comfy Router la ruta (`/v2/models/meshy/{model}`) lo suministra, así que puede omitirse o enviarse como null. Router escribe aquí el modelo que nombra la ruta después de la validación.

auto_polycount

boolean

Deja que Meshy elija la cantidad de caras a partir de la imagen de entrada. Solo aplica a meshy-t2.5 y meshy-t3-preview. Con cualquier otro ai_model, o junto con target_polycount, Meshy rechaza la solicitud con un 400.

auto_size

boolean

predeterminado:"false"

Estima la altura real del objeto y escala el modelo a esa medida.

decimation_mode

integer

Nivel de reducción de caras. 1 es ultra, 2 es high, 3 es medium, 4 es low.Valores posibles: `1`, `2`, `3`, `4`

enable_pbr

boolean

predeterminado:"false"

Genera mapas de metallic, roughness y normal además del color base.

geometry_resolution

string

predeterminado:"\"standard\""

Resolución de geometría de la malla. 2k y 4k ejecutan la pasada Ultra y necesitan ai_model meshy-7.5, meshy-7.1 o latest.Valores posibles: `standard`, `2k`, `4k`

image_enhancement

boolean

predeterminado:"true"

Deja que Meshy mejore primero la imagen de entrada.

image_url

string

Una URL pública o un data URI de una imagen jpg, jpeg o png. Requerido si no se proporciona input_task_id.

input_task_id

string

El ID de una tarea de Meshy completada con éxito cuya imagen usa Meshy. Requerido si no se proporciona image_url.

low_poly_detail

string

predeterminado:"\"low\""

Cantidad de caras del modelo low-poly. Requiere add_low_poly en true.Valores posibles: `high`, `low`

low_poly_target_formats

`glb`, `fbx`, `usdz`[]

Formatos del modelo low-poly. glb siempre se incluye. Requiere add_low_poly en true.

moderation

boolean

Filtra la entrada en busca de contenido dañino.

multi_view_thumbnails

boolean

Entrega también imágenes de vista previa desde cuatro lados en output.thumbnail_urls.

origin_at

string

Posición del origen.Valores posibles: `bottom`, `center`

pose_mode

string

Genera el modelo en pose A o pose T.Valores posibles: `a-pose`, `t-pose`

remove_lighting

boolean

Meshy v2 ignora este parámetro.

save_pre_remeshed_model

boolean

Conserva también un archivo GLB anterior al paso de remesh.

should_remesh

boolean

Ejecuta el paso de remesh.

should_texture

boolean

predeterminado:"true"

Cuando es false, Meshy entrega una malla sin texturas e ignora los parámetros de textura.

target_formats

`glb`, `obj`, `fbx`, `stl`, `usdz`, `3mf`[]

Los formatos de modelo a generar. Image to 3D, Multi-Image to 3D, Retexture y Relief entregan solo glb cuando se omite esto.

target_polycount

integer

La cantidad de polígonos objetivo de la malla.

texture_image_url

string

Una imagen que guía la textura. No la envíes junto con texture_prompt.

texture_model

string

El modelo de textura, meshy-7 o meshy-n1. Requerido a menos que should_texture sea false.

texture_prompt

string

Un prompt de texto que guía la textura. No lo envíes junto con texture_image_url.

texture_resolution

string

predeterminado:"\"2k\""

Resolución de la textura. 4k y 8k necesitan texture_model meshy-7.Valores posibles: `2k`, `4k`, `8k`

thumbnail_resolution

integer

predeterminado:"512"

El tamaño de la imagen de vista previa en píxeles.Valores posibles: `512`, `1024`

topology

string

predeterminado:"\"triangle\""

Especifica la topología del modelo generado.Valores posibles: `quad`, `triangle`

Generado a partir del esquema que Router sirve en `GET /v2/models/meshy/meshy-t3-preview-image-to-3d/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

consumed_credits

integer

Créditos de Meshy que consumió la tarea. 0 si la tarea falló. Null si Meshy todavía no pudo leer el cargo.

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

El resultado de la tarea. Null hasta que la tarea se complete con éxito. Los campos que aparecen dependen del tipo de tarea. Un campo que la tarea no produjo es null.

output.alpha_thumbnail_url

string

URL descargable de la vista previa de imagen con fondo transparente. Solo para Text to 3D.

output.animation_fbx_url

string

URL descargable de la animación en formato FBX. Solo para Animation.

output.animation_glb_url

string

URL descargable de la animación en formato GLB. Solo para Animation.

output.basic_animations

object

Las animaciones de caminar y correr que Meshy agrega a un personaje con rig.

output.basic_animations.running_armature_glb_url

string

URL descargable del armature de la animación de correr en formato GLB.

output.basic_animations.running_fbx_url

string

URL descargable de la animación de correr en formato FBX.

output.basic_animations.running_glb_url

string

URL descargable de la animación de correr en formato GLB.

output.basic_animations.walking_armature_glb_url

string

URL descargable del armature de la animación de caminar en formato GLB.

output.basic_animations.walking_fbx_url

string

URL descargable de la animación de caminar en formato FBX.

output.basic_animations.walking_glb_url

string

URL descargable de la animación de caminar en formato GLB.

output.depth_map_url

string

URL descargable de la imagen de mapa de profundidad. Solo para Relief.

output.duration_ms

integer

La duración del video de entrada en milisegundos, tal como Meshy la midió al crear la tarea. Solo para Video to Motion.

output.low_poly

object

El modelo low-poly horneado que devuelve una tarea cuando la solicitud establece add_low_poly en true. Envía su id como input_task_id a Retexture para agregarle color.

output.low_poly.id

string

Id de la tarea del modelo low-poly. Null cuando status es FAILED.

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

SUCCEEDED o FAILED. Con FAILED la tarea principal igual se completa con éxito y Meshy reembolsa los créditos del low-poly.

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

URL descargables de los archivos del modelo, una por cada formato que generó la tarea. Model Edit entrega un GLB sin textura. Relief puede entregar un objeto vacío cuando solo generó un mapa de profundidad.

output.model_urls.3mf

string

URL descargable del archivo 3MF.

output.model_urls.blend

string

URL descargable del archivo de Blender. Solo para Remesh.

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

El formato del clip de movimiento, siempre glb. Solo para Video to Motion.

output.motion_url

string

URL descargable del clip de movimiento GLB, a 30 fotogramas por segundo. Solo para Video to Motion.

output.processed_animation_fps_fbx_url

string

URL descargable del archivo FBX del posprocesamiento change_fps. Solo para Animation.

output.processed_armature_fbx_url

string

URL descargable del archivo FBX de armature del posprocesamiento extract_armature. Solo para Animation.

output.processed_usdz_url

string

URL descargable del archivo USDZ del posprocesamiento fbx2usdz. Solo para Animation.

output.rigged_character_fbx_url

string

URL descargable del personaje con rig en formato FBX. Solo para Rigging.

output.rigged_character_glb_url

string

URL descargable del personaje con rig en formato GLB. Solo para Rigging.

output.target_polycount

integer

La cantidad de polígonos de un modelo de Smart Topology.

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

Vistas previas desde cuatro lados, cuando multi_view_thumbnails era verdadero.

output.thumbnail_urls.back

string

URL descargable de la vista previa de atrás.

output.thumbnail_urls.front

string

URL descargable de la vista previa del frente.

output.thumbnail_urls.left

string

URL descargable de la vista previa de la izquierda.

output.thumbnail_urls.right

string

URL descargable de la vista previa de la derecha.

preceding_tasks

integer

La cantidad de tareas anteriores. Solo tiene sentido cuando el estado es PENDING.

progress

integer

Progreso de la tarea. 0 si no ha iniciado, 100 cuando se completó correctamente.

started_at

integer

Marca de tiempo de inicio de la tarea, en milisegundos. Nula si no ha iniciado.Formato: `int64`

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

Tipo de tarea, como model-edit.

## Ejemplos

### Entrada
    
    
    {
      "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
      "should_texture": false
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
          "glb": "https://example.invalid/meshy/image-to-3d/model.glb"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/image-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "image-to-3d"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code)

[Meshy T2.5](https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-t2-5/code)[Meshy T3 Preview](https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-t3-preview/code)
