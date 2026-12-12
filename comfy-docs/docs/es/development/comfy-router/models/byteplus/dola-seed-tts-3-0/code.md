---
url: https://docs.comfy.org/es/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/
title: Usa Dola Seed TTS 3.0 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:22.381984+00:00
---

# Usa Dola Seed TTS 3.0 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/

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

# Usa Dola Seed TTS 3.0 con Comfy Router

Copiar páginaCopiar página

Llama a byteplus/dola-seed-tts-3.0 con Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API de `byteplus/dola-seed-tts-3.0`, servido por Comfy Router desde BytePlus. **Entrada:** Texto · **Salida:** Audio

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP directo. **ID del modelo:** `byteplus/dola-seed-tts-3.0` **Endpoint:** `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0`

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
            "byteplus/dola-seed-tts-3.0",
            {
                "language_code": "en",
                "text": "Hello from Comfy Router.",
                "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    const { data } = await comfy.models.run("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/development/comfy-router/queue) repasa el estado, la cancelación y la recogida.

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
                "byteplus/dola-seed-tts-3.0",
                {
                    "language_code": "en",
                    "text": "Hello from Comfy Router.",
                    "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Consulta el estado hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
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
    const handle = await comfy.models.submit("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta el estado hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    
    # 2. Consulta el estado hasta que sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

enable_markdown_filter

boolean

Establece true para analizar Markdown en el texto. Valor predeterminado: false.

enable_subtitle

boolean

Establece true para recibir los tiempos de cada palabra en los eventos de `alignment`. Valor predeterminado: false.

language_code

string

Código de idioma o dialecto de salida, por ejemplo `en` o `zh-CN-x-sichuan`. Valor predeterminado: `auto`. Consulta <https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3-0-language-support>.

model_id

string

Identificador del modelo. Modelo compatible: dola-seed-tts-3.0. Una llamada directa a POST /proxy/byteplus/api/v3/text-to-speech/{voice_id}/streaming debe enviarlo. Comfy Router lo rellena a partir del segmento `{model}` de la ruta.

output_format

object

Formato de audio, frecuencia de muestreo y tasa de bits. A través de Comfy Router, la respuesta completa, incluido el base64, debe caber en unos 168 MB. mp3 a 160000 bps cabe con el texto más largo (10,000 caracteres chinos a velocidad 0.5 son unos 133 MB). El texto largo en pcm puede superar ese límite; esa respuesta falla con un 502 y no se factura. Usa mp3 u ogg_opus para textos largos.

output_format.bit_rate

integer

64000 (predeterminado) o 160000 bps para mp3 y ogg_opus. Omítelo para pcm.

output_format.format

string

mp3 (predeterminado), pcm u ogg_opus.

output_format.sample_rate

integer

8000, 16000, 22050, 24000 (predeterminado), 32000, 44100 o 48000 Hz para mp3 y pcm. ogg_opus siempre es 48000.

silence_duration

number

Silencio en milisegundos que se añade después de la última frase, de 0 a 30000. Valor predeterminado: 0.Alcance: `0` a `30000`

ssml

string

Un documento SSML completo que se pronuncia en lugar de `text`. El marcado también se factura por caracteres.

text

string

El texto que se va a pronunciar, como máximo 10,000 caracteres. Las etiquetas de audio como `[laughs]` dirigen la locución (<https://docs.byteplus.com/en/docs/byteplusvoice/audiotags>). Cada carácter han se factura como 2 caracteres y cualquier otro carácter como 1.

text_normalization

boolean

Establece false para que los números, las fechas y textos similares no se lean como palabras. Valor predeterminado: true.

voice_settings

object

Configuraciones de locución de la voz.

voice_settings.instructions

string[]

Instrucciones de locución, por ejemplo [“Warm and natural”].

voice_settings.pitch

integer

Cambio de tono, de -12 a 12. Valor predeterminado: 0.Alcance: `-12` a `12`

voice_settings.similarity_boost

boolean

Solo para voces clonadas. Establece true para que la locución se acerque más a la voz clonada. Valor predeterminado: false.

voice_settings.speed

number

Multiplicador de la velocidad del habla, de 0.5 a 2.0. Valor predeterminado: 1.0.Alcance: `0.5` a `2`

voice_settings.volume

number

Multiplicador de volumen, de 0.5 a 2.0. Valor predeterminado: 1.0.Alcance: `0.5` a `2`

voice_id

string

requerido

La voz: un id de voz predefinido de <https://docs.byteplus.com/en/docs/byteplusvoice/voicelist-3-0> (solo letras, dígitos, `_` y `-`, con al menos una letra o un dígito). Router lo coloca en la ruta de la solicitud a BytePlus.

Generado a partir del esquema que Router publica en `GET /v2/models/byteplus/dola-seed-tts-3.0/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

text/plain

string

Salida de Comfy Router para BytePlus Seed TTS 3.0: la respuesta propia de BytePlus, devuelta sin cambios. Es JSON delimitado por saltos de línea, un objeto JSON por línea: una línea `ready`, una o más líneas `audio` con fragmentos base64 del audio, líneas `alignment` opcionales y una línea `final`. Decodifica cada fragmento `audio` y anexa los bytes en orden. Router no vuelve a alojar el audio. Router retiene como máximo unos 168 MB de una respuesta. Una respuesta más larga falla con un 502 y Comfy no la factura (consulta `output_format`).

## Ejemplos

### Entrada
    
    
    {
      "language_code": "en",
      "text": "Hello from Comfy Router.",
      "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts"
    }
    

### Salida

Cuerpo no JSON: contenido de tipo `string` en lugar de un documento JSON, devuelto como `text/plain`, por lo que no hay un ejemplo JSON que mostrar. El `Content-Type` y la codificación de la respuesta siguen a la solicitud, como describe el esquema de Salida anterior.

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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code)

[Video Edit Replace Background](https://docs.comfy.org/es/development/comfy-router/models/bria/video-edit-replace-background/code)[Dreamina Seedance 2.0 260128](https://docs.comfy.org/es/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)
