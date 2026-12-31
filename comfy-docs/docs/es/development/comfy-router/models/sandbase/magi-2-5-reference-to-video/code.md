---
url: https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code/
title: Usa Magi 2.5 Reference To Video con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:48.170938+00:00
---

# Usa Magi 2.5 Reference To Video con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code/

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

# Usa Magi 2.5 Reference To Video con Comfy Router

Copiar páginaCopiar página

Llama a sandbase/magi-2.5-reference-to-video mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `sandbase/magi-2.5-reference-to-video`, ofrecida por Comfy Router desde Sandbase. **Entrada:** Imagen, Video, Audio, Texto · **Salida:** Video + Audio

Este modelo solo está disponible en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests` y consulta el resultado periódicamente, como hacen los fragmentos de código de abajo. La ruta síncrona (`POST /v2/models/sandbase/magi-2.5-reference-to-video`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `sandbase/magi-2.5-reference-to-video` **Endpoint:** `POST https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "sandbase/magi-2.5-reference-to-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "generate_audio": True,
                    "images": ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
                    "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
                    "resolution": "1080p",
                },
            )
            print("request_id:", handle.request_id)  # con el ID del modelo, todo lo que necesita otro proceso
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga útil propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("sandbase/magi-2.5-reference-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      images: ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
      prompt: "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      resolution: "1080p",
    });
    console.log("requestId:", handle.requestId); // con el ID del modelo, todo lo que necesita otro proceso
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló provoca un rechazo aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"images\": [\"https://cdn.example.com/jazz-bar.jpg\",\"https://cdn.example.com/player.webp\"], \"prompt\": \"The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.\", \"resolution\": \"1080p\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

aspect_ratio

string

predeterminado:"\"16:9\""

Relación de aspecto de salida.Posibles valores: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`

audios

string[]

Hasta 10 URL HTTPS públicas de clips de audio de referencia en WAV o MP3, de 2 a 30 segundos cada uno y 30 segundos en total.

duration

integer

predeterminado:"5"

Duración del video en segundos, de 4 a 30. El cargo es por segundo.Rango: `4` a `30`

generate_audio

boolean

predeterminado:"true"

Genera audio junto con el video. El precio es el mismo con o sin audio.

images

string[]

Hasta 50 URL HTTPS públicas de imágenes de referencia, cada una de menos de 30 MB.

prompt

string

requerido

Describe cómo usar las referencias, la escena, el movimiento y el sonido. Hasta 20,000 caracteres.

resolution

string

predeterminado:"\"1080p\""

Resolución de salida. Solo está disponible 1080p.Posibles valores: `1080p`

seed

integer

Semilla opcional para la reproducibilidad. Omítela para obtener una semilla aleatoria.Rango: `0` a `4294967295`Formato: `int64`

videos

string[]

Hasta 10 URL HTTPS públicas de videos de referencia MP4 o MOV, de 2 a 30 segundos y hasta 200 MB cada uno, 30 segundos en total. Se rechaza un archivo fragmentado, o uno cuyo encabezado no indique la duración o indique una demasiado larga. Su duración total se cobra por segundo, a un precio menor que el de la salida. El sonido que dura más que la imagen también cuenta.

Generado a partir del esquema que el Router sirve en `GET /v2/models/sandbase/magi-2.5-reference-to-video/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

error

object

Se establece en una ejecución fallida o que agotó el tiempo de espera.

error.message

string

error.type

string

id

string

requerido

ID de ejecución opaco. Úsalo exactamente tal como se devuelve.

model

string

El id de modelo de Sandbase, por ejemplo `sandai/magi-2/text-to-video`.

outputs

object[]

Las salidas generadas. Se omite mientras la ejecución no sea terminal, y también en una ejecución completada cuyas salidas Sandbase aún no ha transferido.

outputs[].content_type

string

El tipo MIME de la salida.

outputs[].url

string

La URL de salida.

status

string

requerido

Estado: pending, running, completed, failed o timeout.

usage

object

Detalles de uso específicos del modelo, cuando Sandbase los informa.

## Ejemplos

### Entrada
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "generate_audio": true,
      "images": [
        "https://cdn.example.com/jazz-bar.jpg",
        "https://cdn.example.com/player.webp"
      ],
      "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      "resolution": "1080p"
    }
    

### Salida
    
    
    {
      "id": "7b14644a-2110-4c80-951a-b216233e04fb",
      "model": "sandai/magi-2.5/text-to-video",
      "outputs": [
        {
          "content_type": "video/mp4",
          "url": "https://example.invalid/sandbase/magi-2.5/output.mp4"
        }
      ],
      "status": "completed"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 31 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code)

[Magi 2.5 Image To Video](https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-5-image-to-video/code)[Magi 2.5 Text To Video](https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-5-text-to-video/code)
