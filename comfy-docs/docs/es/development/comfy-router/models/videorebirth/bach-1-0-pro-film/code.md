---
url: https://docs.comfy.org/es/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/
title: Usa Bach 1.0 Pro Film con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:51.837509+00:00
---

# Usa Bach 1.0 Pro Film con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/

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



Videorebirth

# Usa Bach 1.0 Pro Film con Comfy Router

Copiar páginaCopiar página

Llama a videorebirth/bach-1.0-pro-film mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `videorebirth/bach-1.0-pro-film`, ofrecida por Comfy Router desde Videorebirth. **Entrada:** Texto, Imagen, Video, Audio · **Salida:** Video + Audio

Este modelo solo está disponible en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` y consulta el resultado periódicamente, como hacen los fragmentos de código de abajo. La ruta síncrona (`POST /v2/models/videorebirth/bach-1.0-pro-film`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `videorebirth/bach-1.0-pro-film` **Endpoint:** `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "videorebirth/bach-1.0-pro-film",
                {
                    "input": {
                        "aspect_ratio": "16:9",
                        "duration": 5,
                        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
                        "resolution": "1080p",
                        "task": "t2v",
                    },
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
    const handle = await comfy.models.submit("videorebirth/bach-1.0-pro-film", {
      input: {
        aspect_ratio: "16:9",
        duration: 5,
        prompt: "A cinematic daytime street scene, slow dolly forward, light rain",
        resolution: "1080p",
        task: "t2v",
      },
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
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"prompt\":\"A cinematic daytime street scene, slow dolly forward, light rain\",\"resolution\":\"1080p\",\"task\":\"t2v\"}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

input

object

requerido

El video que se va a generar

input.aspect_ratio

string

Relación de aspecto: 4:3, 3:4, 16:9, 9:16, 21:9, 1:1 o auto. El valor predeterminado es 16:9. i2v siempre usa auto

input.duration

number

Duración de la salida en segundos: de 5 a 16 para t2v e i2v, de 4 a 30 para r2v. El valor predeterminado es 5. Los segundos facturados se redondean hacia arriba al siguiente segundo entero. No se usa en el modo editFormato: `double`

input.end_image_url

string

URL de la imagen del último fotograma para i2v

input.generate_audio

boolean

Indica si el video tiene una pista de audio. El valor predeterminado es true

input.image_url

string

URL de la imagen del primer fotograma para i2v. Envía este campo, end_image_url o ambos

input.prompt

string

requerido

Descripción de texto del video, de hasta 6,500 caracteres. Nombra las referencias como @Image1, @Video1 y @Audio1

input.reference_inputs

object[]

Medios de referencia para r2v. Al menos una imagen o un video. Hasta 3 videos y 3 clips de audio

input.reference_inputs[].start_time

number

Desplazamiento inicial dentro de este recurso, en segundosFormato: `double`

input.reference_inputs[].type

string

requerido

Tipo de medio: image, video o audio. Se factura cada segundo de un video de referencia. Las imágenes y el audio son gratuitos

input.reference_inputs[].url

string

requerido

URL pública HTTP o HTTPS del recurso

input.resolution

string

Resolución de salida: 480p, 1080p o 4k. El valor predeterminado es 1080p. Determina el precio por segundo

input.seed

integer

Semilla aleatoria, de 1 a 100000

input.task

string

Modo de generación: t2v, i2v o r2v. El valor predeterminado es t2v. t2v ignora image_url, end_image_url y reference_inputs

input.task_mode

string

Submodo de referencia: auto o edit. El valor predeterminado es auto. edit requiere task r2v y exactamente un video en reference_inputs, y la duración de la salida es la de ese video

model_name

string

Nombre del modelo: Bach-1.0-Pro, Bach-1.0-Pro-Ads o Bach-1.0-Pro-Film. No distingue entre mayúsculas y minúsculas. En la ruta de Comfy Router se obtiene de la URL y puede omitirse

Generado a partir del esquema que el Router sirve en `GET /v2/models/videorebirth/bach-1.0-pro-film/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

code

integer

Código de resultado, 200 si la operación se completa correctamente

data

object

La tarea

data.completed_at

number

Hora de finalización, marca de tiempo Unix en segundos, presente en una tarea finalizadaFormato: `double`

data.created_at

number

Hora de creación, marca de tiempo Unix en segundosFormato: `double`

data.estimated_seconds

number

Tiempo de generación estimado en segundos, presente mientras la tarea se está procesandoFormato: `double`

data.message

string

Motivo del error, presente cuando status es TASK_FAILED

data.started_at

number

Hora de inicio, marca de tiempo Unix en segundosFormato: `double`

data.status

string

TASK_PENDING, TASK_PROCESSING, TASK_SUCCEEDED o TASK_FAILED

data.task_id

string

El ID de la tarea

data.usage

object

Uso de una tarea finalizada

data.usage.video_output

number

Segundos de salida facturados, redondeados hacia arriba. En el modo edit es la duración del video de referencia. 0 en una tarea fallidaFormato: `double`

data.video_url

string

URL del video terminado, presente cuando status es TASK_SUCCEEDED

message

string

Descripción del resultado

timestamp

number

Hora de la respuesta, marca de tiempo Unix en segundosFormato: `double`

## Ejemplos

### Entrada
    
    
    {
      "input": {
        "aspect_ratio": "16:9",
        "duration": 5,
        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
        "resolution": "1080p",
        "task": "t2v"
      }
    }
    

### Salida
    
    
    {
      "code": 200,
      "data": {
        "completed_at": 1778313700,
        "created_at": 1778313600,
        "started_at": 1778313610,
        "status": "TASK_SUCCEEDED",
        "task_id": "550e8400-e29b-41d4-a716-446655440000",
        "usage": {
          "video_output": 5
        },
        "video_url": "https://example.com/result.mp4"
      },
      "message": "Success",
      "timestamp": 1778313700
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code)

[Bach 1.0 Pro Ads](https://docs.comfy.org/es/development/comfy-router/models/videorebirth/bach-1-0-pro-ads/code)[Bach 1.0 Pro](https://docs.comfy.org/es/development/comfy-router/models/videorebirth/bach-1-0-pro/code)
