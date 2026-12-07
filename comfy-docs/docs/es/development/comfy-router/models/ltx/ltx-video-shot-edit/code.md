---
url: https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-shot-edit/code/
title: Usar LTX Video Shot Edit con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:35.177516+00:00
---

# Usar LTX Video Shot Edit con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-shot-edit/code/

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



LTX

# Usar LTX Video Shot Edit con Comfy Router

Copiar páginaCopiar página

Llama a ltx/ltx-video-shot-edit desde Comfy Router: endpoint, forma de la solicitud y respuesta.

Copiar páginaCopiar página

Referencia de API para `ltx/ltx-video-shot-edit`, servido por Comfy Router de LTX. **Entrada:** Texto, Imagen, Video · **Salida:** Video + Audio

Este modelo solo funciona en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests` y consulta el resultado repetidamente, como hacen los fragmentos de código a continuación. La ruta síncrona (`POST /v2/models/ltx/ltx-video-shot-edit`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recopilación de resultados.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP sin procesar. **ID del modelo:** `ltx/ltx-video-shot-edit` **Endpoint:** `POST https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "ltx/ltx-video-shot-edit",
                {
                    "keyframes": [
                        {
                            "image_uri": "https://example.com/edited-first-frame.png",
                            "time": 0,
                        },
                    ],
                    "prompt": "Change the jacket from blue to red.",
                    "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
                },
            )
            print("request_id:", handle.request_id)  # con el ID del modelo, todo lo que otro proceso necesita
    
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
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("ltx/ltx-video-shot-edit", {
      keyframes: [
        {
          image_uri: "https://example.com/edited-first-frame.png",
          time: 0,
        },
      ],
      prompt: "Change the jacket from blue to red.",
      video_uri: "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
    });
    console.log("requestId:", handle.requestId); // con el ID del modelo, todo lo que otro proceso necesita
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Enviar. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"keyframes\": [{\"image_uri\":\"https://example.com/edited-first-frame.png\",\"time\":0}], \"prompt\": \"Change the jacket from blue to red.\", \"video_uri\": \"https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoger. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

edit_strength

number

predeterminado:"1"

Con qué intensidad se aplica la edición.Formato: `double`

keyframes

object[]

requerido

Imágenes fijas editadas, en cualquier orden.

keyframes[].image_uri

string

requerido

Imagen fija editada como una URL HTTPS de acceso público o un URI de datos base64. PNG, JPEG o WebP, con una relación de aspecto mostrada dentro del 1 % de la del video de origen.

keyframes[].time

number

requerido

Momento del video de origen, en segundos desde su inicio, que reemplaza esta imagen fija. Se redondea al fotograma de origen más cercano y cada fotograma clave debe corresponder a un fotograma distinto.Formato: `double`

prompt

string

requerido

El cambio visual que muestran las imágenes fijas editadas.

video_uri

string

requerido

Video de origen como una URL HTTPS de acceso público o un URI de datos base64, de hasta 200 MB por URL o 15 MB como URI de datos. fps constante de 20 a 30, como máximo 241 fotogramas, como máximo 1920 píxeles en el lado largo y 1080 en el lado corto.

Generado a partir del esquema que Router sirve en `GET /v2/models/ltx/ltx-video-shot-edit/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

completed_at

string

Marca de tiempo de finalización de la tarea (ISO 8601)

created_at

string

Marca de tiempo de creación de la tarea (ISO 8601)

error

object

Presente cuando el estado es failed

error.message

string

error.type

string

id

string

Identificador único de la tarea

result

object

Presente cuando el estado es completed; las URL de salida caducan 24 horas después de completarse

result.video_url

string

URL del video generado

status

string

Estado de la tarea (pending, processing, completed, failed)

## Ejemplos

### Entrada
    
    
    {
      "keyframes": [
        {
          "image_uri": "https://example.com/edited-first-frame.png",
          "time": 0
        }
      ],
      "prompt": "Change the jacket from blue to red.",
      "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4"
    }
    

### Salida
    
    
    {
      "completed_at": "2026-01-01T00:02:30Z",
      "created_at": "2026-01-01T00:00:00Z",
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "result": {
        "video_url": "https://example.invalid/ltx/shot-edit.mp4"
      },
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/ltx/ltx-video-shot-edit/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/ltx/ltx-video-shot-edit/code)

[Composición de video LTX](https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-compositing/code)[LTX Video To Video Hdr](https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-to-video-hdr/code)
