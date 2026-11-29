---
url: https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-0/code/
title: Usar Kling 4.0 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-29T16:04:46.147746+00:00
---

# Usar Kling 4.0 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-0/code/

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



Kling

# Usar Kling 4.0 con Comfy Router

Copiar páginaCopiar página

Llama a kling/kling-4.0 a través de Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `kling/kling-4.0`, servida por Comfy Router desde Kling. **Entrada:** Texto, Imagen, Video · **Salida:** Video

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada por HTTP sin procesar. **ID del modelo:** `kling/kling-4.0` **Endpoint:** `POST https://api.comfy.org/v2/models/kling/kling-4.0`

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
            "kling/kling-4.0",
            {
                "contents": [
                    {
                        "text": "The fox turns toward the camera.",
                        "type": "prompt",
                    },
                    {
                        "type": "first_frame",
                        "url": "https://example.com/fox.png",
                    },
                ],
                "settings": {
                    "duration": 3,
                    "resolution": "720p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    const { data } = await comfy.models.run("kling/kling-4.0", {
      contents: [
        {
          text: "The fox turns toward the camera.",
          type: "prompt",
        },
        {
          type: "first_frame",
          url: "https://example.com/fox.png",
        },
      ],
      settings: {
        duration: 3,
        resolution: "720p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-4.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"The fox turns toward the camera.\",\"type\":\"prompt\"},{\"type\":\"first_frame\",\"url\":\"https://example.com/fox.png\"}], \"settings\": {\"duration\":3,\"resolution\":\"720p\"}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/kling/kling-4.0/requests`. Router responde `201` con un `request_id` en cuanto admite la ejecución, y puedes recoger el resultado cuando esté listo, desde este proceso o desde otro. [La entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recogida.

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
                "kling/kling-4.0",
                {
                    "contents": [
                        {
                            "text": "The fox turns toward the camera.",
                            "type": "prompt",
                        },
                        {
                            "type": "first_frame",
                            "url": "https://example.com/fox.png",
                        },
                    ],
                    "settings": {
                        "duration": 3,
                        "resolution": "720p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # con el ID del modelo, es todo lo que necesita otro proceso
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud fallida o cancelada genera aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    const handle = await comfy.models.submit("kling/kling-4.0", {
      contents: [
        {
          text: "The fox turns toward the camera.",
          type: "prompt",
        },
        {
          type: "first_frame",
          url: "https://example.com/fox.png",
        },
      ],
      settings: {
        duration: 3,
        resolution: "720p",
      },
    });
    console.log("requestId:", handle.requestId); // con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud fallida o cancelada se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-4.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"The fox turns toward the camera.\",\"type\":\"prompt\"},{\"type\":\"first_frame\",\"url\":\"https://example.com/fox.png\"}], \"settings\": {\"duration\":3,\"resolution\":\"720p\"}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/kling/kling-4.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

contents

object[]

El prompt y el medio de entrada. Los tipos de los elementos eligen la operación de Kling: si solo contiene elementos “prompt”, “first_frame”, “middle_frame” y “last_frame”, se selecciona imagen a video (un prompt y hasta 10 fotogramas); si contiene cualquier elemento “refer_image”, “feature_video”, “base_video”, “element” o “voice”, se selecciona omni video; un `contents` ausente o vacío se mantiene en texto a video. Omni video acepta hasta 15 entradas más el elemento de prompt (16 elementos en total), con como máximo 10 imágenes (fotogramas y “refer_image”), 5 videos (“feature_video” y “base_video”, como máximo un “base_video”), 7 elementos y 3 voces; una solicitud que supere cualquiera de estos límites se rechaza con un 422 que nombra `contents`. Para usar un sujeto, agrega un elemento `{"type": "element", "element_id": "<Kling element ID>", "id": "hero"}`; para usar una voz, agrega un elemento `{"type": "voice", "voice_id": "<Kling voice ID>", "id": "narrator"}`. Ambos necesitan un `id`, y el elemento de prompt se refiere a ellos como @hero y @narrator. Los IDs de elemento y los IDs de voz personalizados pertenecen a la cuenta de Kling que los creó. Una solicitud con un “feature_video”, un “base_video” o un elemento de personaje de video se factura a la tarifa de entrada de video.

contents[].element_id

string

ID de elemento de Kling, cuando type es “element”. Un elemento es un sujeto (un personaje o un objeto) que ya existe en Kling; este elemento lo nombra y no lo sube. Kling limita los IDs de elemento a la cuenta de Kling que los creó, así que un ID creado en otra cuenta de Kling no se resuelve. Hasta 7 elementos por solicitud de omni video. Un elemento de personaje de video se factura a la tarifa de entrada de video; comfy-api no puede distinguirlo a partir del `element_id`, así que la estimación puede contarlo a la tarifa menor.

contents[].id

string

ID de referencia para esta entrada, elegido por quien llama, que el prompt usa como @id. Debe ser único dentro de la tarea. Requerido para “element” y “voice”.

contents[].text

string

Prompt de texto, cuando type es “prompt”. Hasta 26,000 caracteres en inglés o 11,000 caracteres en otros idiomas; comfy-api exige de 1 a 26,000 caracteres, y Kling rechaza por su cuenta el texto más largo que no sea en inglés. Para referirte a otro elemento, escribe @ seguido del `id` de ese elemento: con un elemento cuyo `id` es “hero” y un elemento de voz cuyo `id` es “narrator”, escribe por ejemplo “@hero walks into the room and @narrator says hello”.

contents[].type

string

requerido

Tipo de entrada. Imagen a video acepta solo “prompt”, “first_frame”, “middle_frame” y “last_frame”, y rechaza cualquier otro tipo. Omni video también acepta “refer_image”, “feature_video” (un video de referencia), “base_video” (el video a editar, como máximo uno), “element” (un sujeto, nombrado por `element_id`) y “voice” (una voz, nombrada por `voice_id`). El id de Comfy Router kling/kling-4.0-flash no acepta `contents` en absoluto. Las rutas /proxy de Kling 4.0 Flash imagen a video y omni video aceptan un conjunto más reducido que Kling 4.0: “prompt” y “first_frame” para imagen a video, y “prompt”, “first_frame”, “refer_image”, “feature_video”, “base_video” y “element” para omni video, sin “voice”.Valores posibles: `prompt`, `first_frame`, `middle_frame`, `last_frame`, `refer_image`, `feature_video`, `base_video`, `element`, `voice`

contents[].url

string

URL de imagen o video, cuando type es un fotograma, “refer_image”, “feature_video” o “base_video”. Las imágenes también pueden estar en Base64. Las imágenes son .jpg, .jpeg o .png de hasta 30MB, de al menos 300px por lado, con una relación de aspecto entre 2:5 y 5:2. Los videos son .mp4 o .mov de hasta 300MB y de 3 a 30 segundos de duración.

contents[].voice_id

string

ID de voz de Kling, cuando type es “voice”: una voz predefinida de Kling o una voz personalizada. Kling limita los IDs de voz personalizados a la cuenta de Kling que los creó. Hasta 3 voces por solicitud de omni video. Las rutas /proxy de Kling 4.0 Flash no aceptan elementos de voz, y el id de Router kling/kling-4.0-flash no acepta `contents`.

options

object

Configuración general, como las opciones de marca de agua. `options.callback_url` y `options.external_task_id` no son compatibles con Kling 4.0; Comfy Router rechaza una solicitud que establezca cualquiera de los dos dentro de `options`. Un `callback_url` o `external_task_id` de nivel superior no forma parte de este esquema y se elimina antes de que la solicitud llegue a Kling.

options.watermark_info

object

Si se generan resultados con marca de agua de forma simultánea. Las marcas de agua personalizadas no son compatibles. Un null explícito se trata como ausente, igual que lo hacen la comprobación de /proxy Kling 4.0 y Kling.

options.watermark_info.enabled

boolean

verdadero significa generar el resultado con marca de agua, falso significa no generarlo. Predeterminado: falso.

prompt

string

Prompt de texto a video. Requerido cuando `contents` está ausente o vacío, y se rechaza junto con un `contents` no vacío. Hasta 26,000 caracteres en inglés o 11,000 caracteres en otros idiomas; comfy-api exige de 1 a 26,000 caracteres, y Kling rechaza por su cuenta el texto más largo que no sea en inglés.

settings

object

requerido

Configuración de salida, como resolución, relación de aspecto y duración.

settings.aspect_ratio

string

Relación de aspecto (ancho:alto) de los fotogramas generados. Una de “21:9”, “16:9”, “9:16”, “1:1”, “4:3” o “3:4” para texto a video (predeterminada “16:9”), esas u “adaptive” para omni video (predeterminada “adaptive”). Imagen a video sigue a las imágenes. Un null explícito se trata como ausente, igual que lo hacen la comprobación de /proxy Kling 4.0 y Kling.Valores posibles: `21:9`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `adaptive`

settings.duration

integer

Duración del video en segundos, de 3 a 30. Es requerida a menos que `contents` contenga un “base_video”, donde una edición puede omitirla para conservar la duración del video base. Esa llamada se retiene y se estima en el máximo de 30 segundos con la resolución solicitada, un límite superior más que el precio, y se factura según el precio que Kling reporta para la tarea finalizada.Rango: `3` a `30`

settings.dynamic_range

string

Rango dinámico del video generado. Uno de “sdr” o “hdr”. Predeterminado “sdr”. “hdr” necesita una resolución “1080p” o “4k” y se rechaza en “720p”. Un video HDR cuesta más por segundo de salida. Un null explícito se trata como ausente, igual que lo hacen la verificación de /proxy Kling 4.0 y Kling.Valores posibles: `sdr`, `hdr`

settings.resolution

string

requerido

Resolución del video generado. Uno de “720p”, “1080p” o “4k”. Requerido.Valores posibles: `720p`, `1080p`, `4k`

Generado a partir del esquema que Router sirve en `GET /v2/models/kling/kling-4.0/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

code

integer

Código de error. 0 indica éxito.

data

object[]

Tareas que coinciden con la consulta.

data[].billing

object[]

Detalles de facturación de la tarea.

data[].billing[].amount

string

Cantidad consumida, con precisión de dos decimales.

data[].billing[].cash_type

string

Cuenta de efectivo de la que se cobró el cargo (solo está presente cuando charge_type es “cash”), por ejemplo “balance”. Algunas tareas lo devuelven; otras pueden omitirlo.

data[].billing[].charge_type

string

Tipo de cuenta de consumo. “cash” para saldo, “unit” para un paquete de recursos.

data[].billing[].currency

string

Código de moneda ISO 4217 de `amount` y `list_price`, por ejemplo “USD”. Algunas tareas lo devuelven; otras pueden omitirlo.

data[].billing[].list_price

string

Precio de lista de la tarea antes de cualquier descuento, como cadena decimal. Algunas tareas lo devuelven; otras pueden omitirlo.

data[].billing[].package_type

string

Tipo de paquete de recursos consumibles (solo está presente cuando charge_type es “unit”). Uno de “video”, “image” o “audio”.

data[].create_time

integer

Hora de creación de la tarea. Marca de tiempo Unix en milisegundos.Formato: `int64`

data[].external_id

string

El ID de tarea personalizado para esta tarea, si existe.

data[].id

string

El ID de la tarea.

data[].message

string

Información del estado de la tarea, que muestra el motivo del fallo cuando la tarea falla.

data[].outputs

object[]

Salidas generadas para la tarea.

data[].outputs[].duration

string

Duración del video generado en segundos.

data[].outputs[].group_id

string

Marcador de agrupación, presente solo para imágenes agrupadas.

data[].outputs[].id

string

ID de salida generado por el sistema.

data[].outputs[].mp3_duration

string

Duración del audio MP3 generado en segundos.

data[].outputs[].mp3_url

string

URL del MP3 del audio generado (protegida contra enlaces directos).

data[].outputs[].name

string

Nombre del material generado.

data[].outputs[].owned_by

string

Fuente del material. “kling” denota la biblioteca oficial; los números son IDs de creadores.

data[].outputs[].status

string

Estado del material. Uno de “succeeded” o “deleted”.

data[].outputs[].type

string

Tipo de contenido de la salida. Uno de “video”, “image”, “audio”, “voice” o “element”.

data[].outputs[].url

string

URL del resultado generado (protegida contra enlaces directos). Se borra después de 30 días.

data[].outputs[].watermark_url

string

URL del resultado con marca de agua (protegida contra enlaces directos).

data[].outputs[].wav_duration

string

Duración del audio WAV generado en segundos.

data[].outputs[].wav_url

string

URL del WAV del audio generado (protegida contra enlaces directos).

data[].status

string

Estado de la tarea. Uno de “submitted”, “processing”, “succeeded” o “failed”.

data[].update_time

integer

Hora de actualización de la tarea. Marca de tiempo Unix en milisegundos.Formato: `int64`

message

string

Mensaje de error.

request_id

string

ID de solicitud generado por el sistema.

## Ejemplos

### Entrada
    
    
    {
      "contents": [
        {
          "text": "The fox turns toward the camera.",
          "type": "prompt"
        },
        {
          "type": "first_frame",
          "url": "https://example.com/fox.png"
        }
      ],
      "settings": {
        "duration": 3,
        "resolution": "720p"
      }
    }
    

### Salida
    
    
    {
      "code": 0,
      "data": [
        {
          "create_time": 1798761600000,
          "id": "kling-v2-task-7c8d9e0f1a2b",
          "message": "",
          "outputs": [
            {
              "duration": "5",
              "id": "kling-v2-output-2b1a0f9e8d7c",
              "type": "video",
              "url": "https://example.invalid/kling/v2/generated.mp4"
            }
          ],
          "status": "succeeded",
          "update_time": 1798761820000
        }
      ],
      "message": "SUCCEED",
      "request_id": "3d7e5c91-0b42-4f68-9a13-8e2c6d4b0a75"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/kling/kling-4-0/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/kling/kling-4-0/code)

[Kling 3.0 Turbo](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-3-0-turbo/code)[Kling 4.0 Flash](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-0-flash/code)
