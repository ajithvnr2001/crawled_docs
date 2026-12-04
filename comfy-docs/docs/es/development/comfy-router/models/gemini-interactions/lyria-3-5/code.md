---
url: https://docs.comfy.org/es/development/comfy-router/models/gemini-interactions/lyria-3-5/code/
title: Usar Lyria 3.5 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:59.357241+00:00
---

# Usar Lyria 3.5 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/gemini-interactions/lyria-3-5/code/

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



Gemini Interactions

# Usar Lyria 3.5 con Comfy Router

Copiar páginaCopiar página

Llama a gemini-interactions/lyria-3.5 mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de la API para `gemini-interactions/lyria-3.5`, servida por Comfy Router desde Gemini Interactions. **Entrada:** Texto, Imagen · **Salida:** Audio + Texto

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP sin procesar. **ID del modelo:** `gemini-interactions/lyria-3.5` **Endpoint:** `POST https://api.comfy.org/v2/models/gemini-interactions/lyria-3.5`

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
            "gemini-interactions/lyria-3.5",
            {
                "input": "Reply with the single word: ok",
                "stream": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("gemini-interactions/lyria-3.5", {
      input: "Reply with the single word: ok",
      stream: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/gemini-interactions/lyria-3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"stream\": false}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/gemini-interactions/lyria-3.5/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recogida.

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
                "gemini-interactions/lyria-3.5",
                {
                    "input": "Reply with the single word: ok",
                    "stream": False,
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("gemini-interactions/lyria-3.5", {
      input: "Reply with the single word: ok",
      stream: false,
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/gemini-interactions/lyria-3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"stream\": false}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/gemini-interactions/lyria-3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/gemini-interactions/lyria-3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

input

object

requerido

Ya sea una cadena de prompt o un arreglo de partes de contenido tipadas (text, image, audio, video, document), opcionalmente agrupadas en turnos `{role, content}`. Una parte de video se acepta en línea, `{"type":"video","data":"<base64>","mime_type":"video/mp4"}`, donde `mime_type` es uno de `video/mp4`, `video/mpeg`, `video/mpg`, `video/mov`, `video/avi`, `video/x-flv`, `video/webm`, `video/wmv` o `video/3gpp`, y Gemini Omni acepta clips de hasta 15 s. Una parte de video también puede indicarse mediante una URL de recurso firmada por Comfy en `uri`. Ese video se obtiene en el servidor (hasta 20 MiB cada uno y 40 MiB en conjunto, como máximo 4 de esas partes, en formato mp4, mov, webm, mpeg o 3gpp) y se envía a Google en línea, conservando los demás campos de la parte. Cualquier otro `uri` de video http(s) se rechaza con un 400 antes de llegar a Google (un uri de Gemini Files API en `generativelanguage.googleapis.com`, o una URL de YouTube, se pasa a Google sin cambios). Las partes de imagen y audio todavía pueden indicarse mediante `uri`.

model

string

Identificador del modelo de Gemini: `gemini-omni-1.2-flash` o `gemini-omni-1.1-flash` (disponibilidad general), el obsoleto `gemini-omni-flash-preview`, o `lyria-3.5` (generación de canciones completas de Google Lyria 3.5, facturada por canción). En la ruta de Comfy Router `POST /v2/models/gemini-interactions/{model}` se toma de la ruta y puede omitirse. Esas cuatro grafías (el conjunto que Comfy Router identifica como `gemini-interactions/<model>`) son las que atiende esta operación (supportedGeminiInteractionModels); se escriben aquí en lugar de restringirse a un enum, porque el proxy valida el modelo por sí mismo y responde con su propio 400 ante una grafía que no atiende.

previous_interaction_id

string

ID de una interacción almacenada previa, que habilita la edición de video multiturno con estado.

Generado a partir del esquema que Router sirve en `GET /v2/models/gemini-interactions/lyria-3.5/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

id

string

model

string

object

string

status

string

requerido

Siempre `completed` en una respuesta de Router. Los demás estados del proveedor (`in_progress`, `requires_action`, `failed`, `cancelled`, `incomplete`, `budget_exceeded`) no llegan a quien llama a través de Router como un 200; se devuelven como un error de Comfy Router que incluye el cuerpo del proveedor.Valores posibles: `completed`

steps

object[]

requerido

La línea de tiempo de la interacción, en orden. Aquí se acota desde el `steps` sin tipar de `GeminiInteraction` para que la hoja de salida sea direccionable; el proveedor sigue agregando tipos de paso, por lo que un elemento es `additionalProperties: true` y solo se declaran los campos que lee quien llama a Router.

steps[].content

object[]

Los bloques de contenido tipados de este paso.

steps[].content[].data

string

Medio en línea codificado en base64, en un bloque de medios entregado en línea. Google limita los medios en línea a 4 MB y exige `delivery: uri` por encima de ese tamaño.

steps[].content[].mime_type

string

Tipo de medio de `data` o `uri`, en un bloque de medios.

steps[].content[].text

string

El texto generado. Está presente en un bloque `text`, y esta es la hoja que verifica el caso nocturno del SDK de Router: concretamente en un paso `model_output` (`steps[type=model_output].content[].text`).

steps[].content[].type

string

Tipo de bloque: `text`, `image`, `audio`, `video` o `document`.

steps[].content[].uri

string

Referencia a medios entregados fuera de banda, que quien llama obtiene desde el URI que indica.

steps[].type

string

Tipo de paso. `model_output` es la respuesta generada; `user_input` es el turno propio de quien llama, devuelto por la ruta de recuperación; `thought` es razonamiento interno. Los pasos de herramientas (`function_call`, `function_result`, `code_execution_call`, `google_search_call`, …) son abiertos y Google les agrega más.

usage

object

Uso de tokens de una interacción de Gemini.

usage.input_tokens_by_modality

object[]

Recuento de tokens de una modalidad.

usage.input_tokens_by_modality[].modality

string

Uno de `text`, `image`, `audio`, `video`, `document`.

usage.input_tokens_by_modality[].tokens

integer

usage.output_tokens_by_modality

object[]

Recuento de tokens de una modalidad.

usage.output_tokens_by_modality[].modality

string

Uno de `text`, `image`, `audio`, `video`, `document`.

usage.output_tokens_by_modality[].tokens

integer

usage.total_cached_tokens

integer

usage.total_input_tokens

integer

usage.total_output_tokens

integer

usage.total_thought_tokens

integer

usage.total_tokens

integer

## Ejemplos

### Entrada
    
    
    {
      "input": "Reply with the single word: ok",
      "stream": false
    }
    

### Salida
    
    
    {
      "id": "interactions/3f6c1a90-2b47-4d18-9a55-7c0e8b21d4f3",
      "object": "interaction",
      "status": "completed",
      "steps": [
        {
          "content": [
            {
              "text": "ok",
              "type": "text"
            }
          ],
          "type": "model_output"
        }
      ],
      "usage": {
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 9
          }
        ],
        "output_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 2
          }
        ],
        "total_cached_tokens": 0,
        "total_input_tokens": 9,
        "total_output_tokens": 2,
        "total_thought_tokens": 0,
        "total_tokens": 11
      }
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/gemini-interactions/lyria-3-5/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/gemini-interactions/lyria-3-5/code)

[Gemini Omni Flash Preview](https://docs.comfy.org/es/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code)[Gemini 2.5 Flash Image](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-2-5-flash-image/code)
