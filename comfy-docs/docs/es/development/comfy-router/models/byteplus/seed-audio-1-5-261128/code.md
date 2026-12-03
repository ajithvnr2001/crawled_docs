---
url: https://docs.comfy.org/es/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code/
title: Usa Seed Audio 1.5 261128 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:15.657163+00:00
---

# Usa Seed Audio 1.5 261128 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code/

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



BytePlus

# Usa Seed Audio 1.5 261128 con Comfy Router

Copiar páginaCopiar página

Llama a byteplus/seed-audio-1-5-261128 mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de la API para `byteplus/seed-audio-1-5-261128`, servida por Comfy Router desde BytePlus. **Entrada:** Texto, Imagen, Audio, Video · **Salida:** Audio + Video

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada por HTTP sin procesar. **ID del modelo:** `byteplus/seed-audio-1-5-261128` **Endpoint:** `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128`

  * Esperar el resultado

  * Encolar y recoger más tarde




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Reads COMFY_API_KEY from the environment.
    # The SDK automatically creates an idempotency key and reuses it for automatic retries.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seed-audio-1-5-261128",
            {
                "content": [
                    {
                        "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
                        "type": "text",
                    },
                ],
                "output_format": "mp3",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("byteplus/seed-audio-1-5-261128", {
      content: [
        {
          text: "Read with a calm English voice: 'Hello from Comfy Router.'",
          type: "text",
        },
      ],
      output_format: "mp3",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"Read with a calm English voice: 'Hello from Comfy Router.'\",\"type\":\"text\"}], \"output_format\": \"mp3\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recogida.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Reads COMFY_API_KEY from the environment.
    # Each submit() call mints its own Idempotency-Key and reuses it for automatic retries.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/seed-audio-1-5-261128",
                {
                    "content": [
                        {
                            "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
                            "type": "text",
                        },
                    ],
                    "output_format": "mp3",
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Poll until the request completes, waiting the Retry-After the server names.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # The provider's own payload, the same value models.run() returns.
            # A request that failed or was cancelled raises the typed Router error here.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // Each submit() call mints its own Idempotency-Key and reuses it for automatic retries.
    const handle = await comfy.models.submit("byteplus/seed-audio-1-5-261128", {
      content: [
        {
          text: "Read with a calm English voice: 'Hello from Comfy Router.'",
          type: "text",
        },
      ],
      output_format: "mp3",
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Poll until the request completes, waiting the Retry-After the server names.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // The same result models.run() returns. A request that failed or was cancelled rejects here.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Submit. Router answers 201 with request_id, status_url, response_url and cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"Read with a calm English voice: 'Hello from Comfy Router.'\",\"type\":\"text\"}], \"output_format\": \"mp3\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

audio_config

object

audio_config.loudness_rate

integer

Volumen. 100 es 2x y -50 es 0.5x. Predeterminado: 0.Rango: `-50` a `100`

audio_config.pitch_rate

integer

Tono. Predeterminado: 0.Rango: `-12` a `12`

audio_config.sample_rate

integer

8000, 16000, 24000, 32000, 44100 (predeterminada) o 48000. ogg_opus solo admite 48000.

audio_config.speech_rate

integer

Velocidad. 100 es 2x y -50 es 0.5x. Predeterminado: 0.Rango: `-50` a `100`

content

object[]

requerido

Las entradas. Los roles seleccionan el modo. Texto a audio: un elemento `text` y de 0 a 6 elementos `audio_url` con rol `reference_audio` para fijar la voz, o un elemento `image_url` con rol `reference_image` (una imagen no se puede combinar con audio ni con video). Doblaje de video: un elemento `text`, un `video_url` con rol `reference_video` y elementos `reference_audio` opcionales. Traducción de video: un `video_url` con rol `dubbing_video` y sin texto. Separación de pistas: un elemento `text` y un `audio_url` con rol `separate_audio`. Los roles de dos modos no se pueden mezclar.

content[].audio_url

object

content[].audio_url.url

string

requerido

Una URL http(s) pública, o una URL de datos base64 solo para un archivo pequeño: la solicitud completa está limitada a 64 MB, así que envía el audio y el video grandes por URL. El audio de referencia es wav o mp3, de 2 a 30 segundos, de 15 MB como máximo y de 180 segundos como máximo entre todos los clips. El audio que se va a separar es de 2 a 360 segundos y de 90 MB como máximo. El video es mp4 o mov, de 4 a 360 segundos, de 480p a 1080p, con una pista de audio. Una imagen es jpeg, png, webp, bmp, tiff, gif, heic o heif, de 300 a 6000 px por lado, con una relación de aspecto de 0.4 a 2.5 y menos de 10 MB.

content[].image_url

object

content[].image_url.url

string

requerido

Una URL http(s) pública, o una URL de datos base64 solo para un archivo pequeño: la solicitud completa está limitada a 64 MB, así que envía el audio y el video grandes por URL. El audio de referencia es wav o mp3, de 2 a 30 segundos, de 15 MB como máximo y de 180 segundos como máximo entre todos los clips. El audio que se va a separar es de 2 a 360 segundos y de 90 MB como máximo. El video es mp4 o mov, de 4 a 360 segundos, de 480p a 1080p, con una pista de audio. Una imagen es jpeg, png, webp, bmp, tiff, gif, heic o heif, de 300 a 6000 px por lado, con una relación de aspecto de 0.4 a 2.5 y menos de 10 MB.

content[].role

string

reference_audio, separate_audio, reference_video, dubbing_video o reference_image.

content[].text

string

El prompt. Indica las líneas completas que se van a decir, la voz, la emoción, el ritmo y cualquier música o efecto de sonido. La traducción de video no toma texto.

content[].type

string

requerido

text, audio_url o video_url.

content[].video_url

object

content[].video_url.url

string

requerido

Una URL http(s) pública, o una URL de datos base64 solo para un archivo pequeño: la solicitud completa está limitada a 64 MB, así que envía el audio y el video grandes por URL. El audio de referencia es wav o mp3, de 2 a 30 segundos, de 15 MB como máximo y de 180 segundos como máximo entre todos los clips. El audio que se va a separar es de 2 a 360 segundos y de 90 MB como máximo. El video es mp4 o mov, de 4 a 360 segundos, de 480p a 1080p, con una pista de audio. Una imagen es jpeg, png, webp, bmp, tiff, gif, heic o heif, de 300 a 6000 px por lado, con una relación de aspecto de 0.4 a 2.5 y menos de 10 MB.

dubbing_config

object

Ajustes para la traducción de video (rol dubbing_video).

dubbing_config.custom_subtitle

object

Un archivo SRT en UTF-8 del idioma de destino desde el que doblar, que omite la traducción automática. Cada segmento es de 15 segundos como máximo. No se puede usar con glosarios.

dubbing_config.custom_subtitle.format

string

requerido

srt

dubbing_config.custom_subtitle.url

string

requerido

dubbing_config.dialogue_enhancement

string

off (predeterminado), low, medium o high.

dubbing_config.glossaries

object[]

Traducciones fijas. No se puede usar con custom_subtitle.

dubbing_config.glossaries[].source

string

requerido

dubbing_config.glossaries[].target

string

requerido

dubbing_config.source_language

string

zh o en. Omítelo para detectar el idioma.

dubbing_config.target_language

string

Obligatorio para la traducción de video. Uno de zh, en, ja, ko, de, fr, pt-BR, th, id, vi, ms, fil, it, ru, nl, pl, tr, sv, es-ES, es-MX, ar, pt-PT, fi, da, no, cs, hu, el, ro o hi.

include

string[]

Salidas adicionales de la traducción de video: video_url, subtitles.srt, subtitles.jsonl, subtitles_source.srt y subtitles_source.jsonl.

model

string

Identificador del modelo. Modelo admitido: seed-audio-1-5-261128. Una llamada directa a POST /proxy/byteplus/api/v3/contents/generations debe proporcionarlo. Comfy Router lo rellena a partir del segmento de ruta `{model}`.

output_format

string

Formato del audio de salida: wav (predeterminado), mp3, pcm u ogg_opus.

Generado a partir del esquema que Router sirve en `GET /v2/models/byteplus/seed-audio-1-5-261128/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

audio_config

object

audio_config.sample_rate

integer

content

object

content.audios

object[]

content.audios[].description

string

content.audios[].type

string

Para la separación de pistas, el tipo de pista (speaker, sfx o bgm).

content.audios[].url

string

URL de descarga, válida durante 24 horas.

content.subtitles

object[]

content.subtitles[].format

string

content.subtitles[].url

string

content.video_url

string

El video doblado, cuando la solicitud incluyó video_url.

created

integer

Formato: `int64`

dubbing_config

object

id

string

model

string

output_format

string

subtitle

boolean

usage

object

usage.duration_ms

integer

Tiempo de uso de BytePlus en milisegundos. En texto a audio puede ser mayor que el audio devuelto. Comfy no lo factura.Formato: `int64`

usage.final_duration_ms

integer

Duración del audio devuelto en milisegundos; en la separación de pistas, la duración de entrada multiplicada por el número de pistas. Comfy factura este valor.Formato: `int64`

## Ejemplos

### Entrada
    
    
    {
      "content": [
        {
          "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
          "type": "text"
        }
      ],
      "output_format": "mp3"
    }
    

### Salida
    
    
    {
      "content": {
        "audios": [
          {
            "url": "https://example.invalid/byteplus/seed-audio-1-5/generated.mp3"
          }
        ]
      },
      "created": 1795664082,
      "id": "0217956640827568823a6d9d4020aa2a",
      "model": "seed-audio-1-5-261128",
      "output_format": "mp3",
      "usage": {
        "duration_ms": 2000,
        "final_duration_ms": 1910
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code)

[Seed Audio 1.0](https://docs.comfy.org/es/development/comfy-router/models/byteplus/seed-audio-1-0/code)[Seedance 1.0 Pro 250528](https://docs.comfy.org/es/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code)
