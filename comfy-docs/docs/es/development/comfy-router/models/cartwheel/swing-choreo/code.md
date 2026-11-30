---
url: https://docs.comfy.org/es/development/comfy-router/models/cartwheel/swing-choreo/code/
title: Usar Swing Choreo con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:35.843271+00:00
---

# Usar Swing Choreo con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/cartwheel/swing-choreo/code/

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



Cartwheel

# Usar Swing Choreo con Comfy Router

Copiar páginaCopiar página

Llama a cartwheel/swing-choreo con Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API de `cartwheel/swing-choreo`, servida por Comfy Router desde Cartwheel. **Entrada:** Texto · **Salida:** 3D

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada por HTTP sin procesar. **Model ID:** `cartwheel/swing-choreo` **Endpoint:** `POST https://api.comfy.org/v2/models/cartwheel/swing-choreo`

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
            "cartwheel/swing-choreo",
            {
                "exportSettings": {
                    "characterID": "char-upload-MHR",
                    "exportType": "glb",
                    "forward": "-Z",
                    "frameRate": 30,
                    "frameStepSize": 1,
                    "up": "Y",
                },
                "prompts": ["two dancers spin and bow"],
                "swingChoreoProperties": {
                    "duration": 8,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    const { data } = await comfy.models.run("cartwheel/swing-choreo", {
      exportSettings: {
        characterID: "char-upload-MHR",
        exportType: "glb",
        forward: "-Z",
        frameRate: 30,
        frameStepSize: 1,
        up: "Y",
      },
      prompts: ["two dancers spin and bow"],
      swingChoreoProperties: {
        duration: 8,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"exportSettings\": {\"characterID\":\"char-upload-MHR\",\"exportType\":\"glb\",\"forward\":\"-Z\",\"frameRate\":30,\"frameStepSize\":1,\"up\":\"Y\"}, \"prompts\": [\"two dancers spin and bow\"], \"swingChoreoProperties\": {\"duration\":8}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recogida.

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
                "cartwheel/swing-choreo",
                {
                    "exportSettings": {
                        "characterID": "char-upload-MHR",
                        "exportType": "glb",
                        "forward": "-Z",
                        "frameRate": 30,
                        "frameStepSize": 1,
                        "up": "Y",
                    },
                    "prompts": ["two dancers spin and bow"],
                    "swingChoreoProperties": {
                        "duration": 8,
                    },
                },
            )
            print("request_id:", handle.request_id)  # con el ID del modelo, es todo lo que necesita otro proceso
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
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
    const handle = await comfy.models.submit("cartwheel/swing-choreo", {
      exportSettings: {
        characterID: "char-upload-MHR",
        exportType: "glb",
        forward: "-Z",
        frameRate: 30,
        frameStepSize: 1,
        up: "Y",
      },
      prompts: ["two dancers spin and bow"],
      swingChoreoProperties: {
        duration: 8,
      },
    });
    console.log("requestId:", handle.requestId); // con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"exportSettings\": {\"characterID\":\"char-upload-MHR\",\"exportType\":\"glb\",\"forward\":\"-Z\",\"frameRate\":30,\"frameStepSize\":1,\"up\":\"Y\"}, \"prompts\": [\"two dancers spin and bow\"], \"swingChoreoProperties\": {\"duration\":8}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras aún se ejecuta.
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

exportSettings

object

requerido

Formato de exportación del movimiento generado.

exportSettings.characterID

string

requerido

Personaje sobre el que se exporta el movimiento, por ejemplo `char-upload-MHR`.

exportSettings.exportType

string

requerido

Formato de exportación, por ejemplo `glb` o `fbx-blender`.

exportSettings.forward

string

requerido

Eje frontal, por ejemplo `-Z`.

exportSettings.frameRate

number

requerido

Frecuencia de cuadros de exportación, por ejemplo 24, 30, 60 o 120.

exportSettings.frameStepSize

number

requerido

Tamaño del paso entre cuadros, normalmente 1.

exportSettings.includeMesh

boolean

Incluye la malla del personaje en la exportación.

exportSettings.keyframeCleaning

string

`none`, `reduce` o `simplify`.

exportSettings.moveInPlace

boolean

Mantiene al personaje en su lugar.

exportSettings.restPose

boolean

Antepone la pose de reposo como cuadro 0. Su valor predeterminado es verdadero.

exportSettings.up

string

requerido

Eje vertical, por ejemplo `Y`.

prompts

string[]

requerido

Exactamente un prompt con al menos un carácter que no sea espacio.

requestedModel

string

Omítelo o envía null cuando uses Comfy Router; el id del modelo selecciona `swing_choreo`.

swingChoreoProperties

object

requerido

Configuraciones de Swing Choreo.

swingChoreoProperties.duration

integer

requerido

Duración de la escena en segundos enteros, de 5 a 15.Alcance: de `5` a `15`

Generado a partir del esquema que Router sirve en `GET /v2/models/cartwheel/swing-choreo/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

items

object[]

Un movimiento generado con las exportaciones de sus actores.

items[].cameraFbxURL

string

FBX de cámara capturado, válido durante 1 hora.

items[].durationSeconds

number

Duración planificada de la escena de Swing Choreo en segundos, por ejemplo 7.416667. Puede diferir de la duración solicitada.

items[].errorMessage

string

items[].exportFilenames

string[]

items[].exportURLs

string[]

Una exportación por actor, en el orden de los actores. Válida durante 1 hora.

items[].jobID

string

items[].outputs

object[]

Actores de Swing Choreo en orden.

items[].outputs[].actorIndex

integer

items[].outputs[].bvhURL

string

items[].outputs[].exportFilename

string

items[].outputs[].exportURL

string

items[].outputs[].mhrFbxURL

string

items[].sourceVideoMediaID

string

items[].status

string

`QUEUED`, `GENERATING`, `COMPLETED`, `FAILED` o `FLAGGED`.

items[].studioPreviewURL

string

Vista previa en MP4, válida durante 12 horas.

items[].title

string

nextToken

string

Presente cuando existen más páginas.

## Ejemplos

### Entrada
    
    
    {
      "exportSettings": {
        "characterID": "char-upload-MHR",
        "exportType": "glb",
        "forward": "-Z",
        "frameRate": 30,
        "frameStepSize": 1,
        "up": "Y"
      },
      "prompts": [
        "two dancers spin and bow"
      ],
      "swingChoreoProperties": {
        "duration": 8
      }
    }
    

### Salida
    
    
    {
      "items": [
        {
          "exportFilenames": [
            "actor0.glb"
          ],
          "exportURLs": [
            "https://example.invalid/cartwheel/actor0.glb"
          ],
          "jobID": "job-1",
          "status": "COMPLETED",
          "studioPreviewURL": "https://example.invalid/cartwheel/preview.mp4",
          "title": "a person waves with the right hand"
        }
      ]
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/cartwheel/swing-choreo/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/cartwheel/swing-choreo/code)

[Omnihuman 2.0](https://docs.comfy.org/es/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)[Swing Sketch](https://docs.comfy.org/es/development/comfy-router/models/cartwheel/swing-sketch/code)
