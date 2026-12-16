---
url: https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-5-preview/code/
title: Usa Kling 4.5 Preview con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:33.733932+00:00
---

# Usa Kling 4.5 Preview con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-5-preview/code/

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

# Usa Kling 4.5 Preview con Comfy Router

Copiar páginaCopiar página

Llama a kling/kling-4.5-preview mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `kling/kling-4.5-preview`, ofrecido por Comfy Router de Kling. **Entrada:** Texto, Imagen · **Salida:** Video

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada por HTTP sin procesar. **ID del modelo:** `kling/kling-4.5-preview` **Endpoint:** `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview`

  * Esperar el resultado

  * Encolar y recoger más tarde




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Lee COMFY_API_KEY del entorno.
    # El SDK crea automáticamente una clave de idempotencia y la reutiliza para reintentos automáticos.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-4.5-preview",
            {
                "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
                "settings": {
                    "duration": 5,
                    "resolution": "480p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para reintentos automáticos.
    const { data } = await comfy.models.run("kling/kling-4.5-preview", {
      prompt: "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      settings: {
        duration: 5,
        resolution: "480p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A lighthouse keeper climbs the stairs at dusk and lights the lamp.\", \"settings\": {\"duration\":5,\"resolution\":\"480p\"}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests`. Router responde `201` con un `request_id` en cuanto admite la ejecución, y puedes recoger el resultado cuando esté listo, ya sea desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) describe el estado, la cancelación y la recogida.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Lee COMFY_API_KEY del entorno.
    # Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para reintentos automáticos.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-4.5-preview",
                {
                    "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
                    "settings": {
                        "duration": 5,
                        "resolution": "480p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Sondea hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # El payload propio del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud fallida o cancelada lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para reintentos automáticos.
    const handle = await comfy.models.submit("kling/kling-4.5-preview", {
      prompt: "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      settings: {
        duration: 5,
        resolution: "480p",
      },
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Sondea hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud fallida o cancelada provoca un rechazo aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A lighthouse keeper climbs the stairs at dusk and lights the lamp.\", \"settings\": {\"duration\":5,\"resolution\":\"480p\"}}"
    
    # 2. Sondea hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

contents

object[]

El prompt y las imágenes de fotogramas para imagen a video. El tipo de cada elemento es “prompt”, “first_frame” o “last_frame”. Un `contents` no vacío selecciona imagen a video.

contents[].text

string

Prompt de texto, cuando el tipo es “prompt”. Hasta 52,000 caracteres en inglés o 22,000 caracteres en otros idiomas.

contents[].type

string

requerido

Tipo de entrada. Uno de “prompt”, “first_frame” o “last_frame”. Envía un primer fotograma, un último fotograma o ambos.Valores posibles: `prompt`, `first_frame`, `last_frame`

contents[].url

string

URL de la imagen o datos Base64, cuando el tipo es “first_frame” o “last_frame”.

draft_id

string

El ID de video de un borrador 480p finalizado, `data[].outputs[].id` de su tarea. Selecciona borrador a video. Solo se acepta un borrador que esta cuenta haya generado en los últimos 14 días.

options

object

Configuración general, como las opciones de marca de agua. `options.callback_url` y `options.external_task_id` no son compatibles con Kling 4.0; Comfy Router rechaza una solicitud que establezca cualquiera de ellos dentro de `options`. Un `callback_url` o `external_task_id` de nivel superior no forma parte de este esquema y se elimina antes de que la solicitud llegue a Kling.

options.watermark_info

object

Si se generan resultados con marca de agua al mismo tiempo. Las marcas de agua personalizadas no son compatibles. Un null explícito se trata como ausente, tal como lo hacen la comprobación de /proxy Kling 4.0 y Kling.

options.watermark_info.enabled

boolean

true significa generar el resultado con marca de agua; false significa no generarlo. Valor predeterminado: false.

prompt

string

Prompt de texto a video. Hasta 52,000 caracteres en inglés o 22,000 caracteres en otros idiomas.

settings

object

Configuración de salida, como la resolución, la relación de aspecto y la duración. No se usa con `draft_id`.

settings.aspect_ratio

string

Relación de aspecto (ancho:alto) de una generación de texto a video. Valor predeterminado: “16:9”. La imagen a video sigue a las imágenes. Un null explícito se trata como ausente.Valores posibles: `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

settings.duration

integer

Duración del video en segundos, de 3 a 45.Alcance: `3` a `45`

settings.prompt_mode

string

Modo de prompt. “director” (predeterminado) amplía el prompt en planos; “precision” sigue el prompt exactamente y está disponible solo para cuentas que Kling incluya en su lista de permitidos.Valores posibles: `director`, `precision`

settings.resolution

string

Resolución del video generado. Una de “480p” (un borrador) o “1080p”.Valores posibles: `480p`, `1080p`

Generado a partir del esquema que Router sirve en `GET /v2/models/kling/kling-4.5-preview/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

code

integer

Código de error. 0 indica éxito.

data

object[]

Tareas que coinciden con la consulta.

data[].create_time

integer

Hora de creación de la tarea. Marca de tiempo Unix en milisegundos.Formato: `int64`

data[].external_id

string

El ID personalizado de esta tarea, si existe.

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

URL del MP3 del audio generado (protegida contra hotlinking).

data[].outputs[].name

string

Nombre del material generado.

data[].outputs[].owned_by

string

Fuente del material. “kling” indica la biblioteca oficial; los números son IDs de creador.

data[].outputs[].status

string

Estado del material. Uno de “succeeded” o “deleted”.

data[].outputs[].type

string

Tipo de contenido de la salida. Uno de “video”, “image”, “audio”, “voice” o “element”.

data[].outputs[].url

string

URL del resultado generado (protegida contra hotlinking). Se borra después de 30 días.

data[].outputs[].watermark_url

string

URL del resultado con marca de agua (protegida contra hotlinking).

data[].outputs[].wav_duration

string

Duración del audio WAV generado en segundos.

data[].outputs[].wav_url

string

URL del WAV del audio generado (protegida contra hotlinking).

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
      "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      "settings": {
        "duration": 5,
        "resolution": "480p"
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

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/kling/kling-4-5-preview/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/kling/kling-4-5-preview/code)

[Kling 4.0](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-0/code)[Kling Image 4.0](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-image-4-0/code)
