---
url: https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-text-to-video/code/
title: Usa Magi 2 Text To Video con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:35.044233+00:00
---

# Usa Magi 2 Text To Video con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-text-to-video/code/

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



Sandbase

# Usa Magi 2 Text To Video con Comfy Router

Copiar páginaCopiar página

Llama a sandbase/magi-2-text-to-video mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `sandbase/magi-2-text-to-video`, servida por Comfy Router desde Sandbase. **Entrada:** Texto · **Salida:** Video + Audio

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `sandbase/magi-2-text-to-video` **Endpoint:** `POST https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video`

  * Esperar el resultado

  * Encolar y recoger más tarde




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Lee COMFY_API_KEY desde el entorno.
    # El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    with Comfy() as client:
        result = client.models.run(
            "sandbase/magi-2-text-to-video",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "generate_audio": True,
                "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
                "resolution": "1080p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY desde el entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("sandbase/magi-2-text-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      prompt: "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
      resolution: "1080p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"prompt\": \"At dawn, waves break gently against the rocks as the camera slowly moves forward.\", \"resolution\": \"1080p\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso u otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recogida.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Lee COMFY_API_KEY desde el entorno.
    # Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "sandbase/magi-2-text-to-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "generate_audio": True,
                    "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
                    "resolution": "1080p",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que otro proceso necesita
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indique el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga útil propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud fallida o cancelada lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY desde el entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("sandbase/magi-2-text-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      prompt: "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
      resolution: "1080p",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que otro proceso necesita
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indique el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud fallida o cancelada se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"prompt\": \"At dawn, waves break gently against the rocks as the camera slowly moves forward.\", \"resolution\": \"1080p\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras aún se está ejecutando.
    curl https://api.comfy.org/v2/models/sandbase/magi-2-text-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

aspect_ratio

string

predeterminado:"\"16:9\""

Relación de aspecto de la salida.Valores posibles: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`

duration

integer

predeterminado:"5"

Duración del video en segundos, de 4 a 30. El cobro es por segundo.Alcance: `4` a `30`

generate_audio

boolean

predeterminado:"true"

Generar audio junto con el video. El precio es el mismo con o sin audio.

prompt

string

requerido

Describe la escena, el movimiento y el sonido. Hasta 15,000 caracteres.

resolution

string

predeterminado:"\"1080p\""

Resolución de la salida. Solo se ofrece 1080p.Valores posibles: `1080p`

seed

integer

Semilla opcional para reproducibilidad. Omítela para usar una semilla aleatoria.Alcance: `0` a `4294967295`Formato: `int64`

Generado a partir del esquema que Router publica en `GET /v2/models/sandbase/magi-2-text-to-video/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

error

object

Se define cuando una ejecución falla o se agota el tiempo de espera.

error.message

string

error.type

string

id

string

requerido

Id de ejecución opaco. Úsalo exactamente como se devuelve.

model

string

El id del modelo de Sandbase, por ejemplo `sandai/magi-2/text-to-video`.

outputs

object[]

Las salidas generadas. Se omiten mientras la ejecución no es terminal, y también en una ejecución completada cuya salida aún no ha transferido Sandbase.

outputs[].content_type

string

El tipo MIME de la salida.

outputs[].url

string

La URL de la salida.

status

string

requerido

Estado: pending, running, completed, failed o timeout.

usage

object

Detalles de uso específicos del modelo, cuando Sandbase los reporta.

## Ejemplos

### Entrada
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "generate_audio": true,
      "prompt": "At dawn, waves break gently against the rocks as the camera slowly moves forward.",
      "resolution": "1080p"
    }
    

### Salida
    
    
    {
      "id": "7b14644a-2110-4c80-951a-b216233e04fb",
      "model": "sandai/magi-2/text-to-video",
      "outputs": [
        {
          "content_type": "video/mp4",
          "url": "https://example.invalid/sandbase/magi-2/output.mp4"
        }
      ],
      "status": "completed"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/sandbase/magi-2-text-to-video/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/sandbase/magi-2-text-to-video/code)

[Magi 2 Reference To Video](https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-reference-to-video/code)[Control Sketch](https://docs.comfy.org/es/development/comfy-router/models/stability/control-sketch/code)
