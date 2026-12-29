---
url: https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/video-upscale-v2/code/
title: Usa Video Upscale V2 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:06.207304+00:00
---

# Usa Video Upscale V2 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/video-upscale-v2/code/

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



Black Forest Labs

# Usa Video Upscale V2 con Comfy Router

Copiar páginaCopiar página

Llama a bfl/video-upscale-v2 mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `bfl/video-upscale-v2`, ofrecida por Comfy Router desde Black Forest Labs. **Entrada:** Video · **Salida:** Video

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `bfl/video-upscale-v2` **Endpoint:** `POST https://api.comfy.org/v2/models/bfl/video-upscale-v2`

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
            "bfl/video-upscale-v2",
            {
                "creativity": 1,
                "input_video": "https://example.com/clip.mp4",
                "upscale_factor": 2,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("bfl/video-upscale-v2", {
      creativity: 1,
      input_video: "https://example.com/clip.mp4",
      upscale_factor: 2,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"creativity\": 1, \"input_video\": \"https://example.com/clip.mp4\", \"upscale_factor\": 2}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "bfl/video-upscale-v2",
                {
                    "creativity": 1,
                    "input_video": "https://example.com/clip.mp4",
                    "upscale_factor": 2,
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
    const handle = await comfy.models.submit("bfl/video-upscale-v2", {
      creativity: 1,
      input_video: "https://example.com/clip.mp4",
      upscale_factor: 2,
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
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"creativity\": 1, \"input_video\": \"https://example.com/clip.mp4\", \"upscale_factor\": 2}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

creativity

integer

predeterminado:"1"

Selecciona el modo y su precio por megapíxel-segundo de salida. 0 es preciso, conserva la fuente y cuesta menos; 1 es creativo y añade detalle, lo que no conserva estrictamente los rostros ni los productos.Rango: `0` a `1`

input_video

string

requerido

Video para hacer upscale, ya sea una URL HTTP(S) o un MP4 codificado en base64 de 50MB como máximo. Como máximo 2560x1440 (3.7 megapíxeles) por fotograma; reduce la escala de una fuente más grande antes de enviarla. Los clips de hasta 60 segundos se procesan completos, un clip ligeramente más largo se corta a los 60 segundos y un clip mucho más largo se rechaza. La salida conserva la frecuencia de fotogramas de la fuente hasta 30 fps; un clip más rápido conserva uno de cada dos fotogramas, por lo que 60 fps se devuelve a 30 fps.

prompt

string

Descripción opcional del contenido del clip en oraciones completas, que orienta el detalle mejorado. El modo creativo ignora las frases de tres palabras o menos y todo lo relacionado con el sonido. Déjalo vacío para un upscale neutro.

safety_tolerance

integer

predeterminado:"2"

Nivel de tolerancia para la moderación de entrada y salida, donde 0 es el más estricto. BFL documenta un máximo de 4, salvo que haya aprobado un nivel superior para la organización.Rango: `0` a `…`

upscale_factor

number

predeterminado:"2"

Escala de salida en relación con la resolución de la fuente, de 1 a 5 en modo creativo y de 1 a 3 en modo preciso. 1 refina el clip en su propio tamaño. La salida conserva la relación de aspecto de la fuente y está limitada a 13.75 megapíxeles por fotograma (1 megapíxel equivale a 1,048,576 píxeles), por lo que una fuente demasiado grande para el factor solicitado se escala en menor medida. No hay opción de resolución; para apuntar a 2K (2560x1440) o 4K (3840x2160), divide la altura objetivo entre la altura de la fuente. Una fuente de 720p llega a 2K con 2 y a 4K con 3; una fuente de 480p llega a 4K con 4.5, solo en modo creativo.Rango: `1` a `5`Formato: `float`

Generado a partir del esquema que el Router sirve en `GET /v2/models/bfl/video-upscale-v2/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

cost

number

Costo en créditos reportado por el proveedor, que se completa cuando la tarea pasa a Listo.Formato: `float`

id

string

requerido

Identificador de tarea de BFL.

progress

number

Progreso de generación opcional reportado por BFL.Rango: `0` a `1`Formato: `float`

result

object

requerido

La generación finalizada. Aquí no puede ser nula: la entrada `required` de este componente es una promesa de que un `200` lleva el resultado, y un `result` anulable la reduciría a una simple comprobación de presencia de la clave.

result.cost

number

Costo de la generación reportado por el proveedor. Este es el número de BFL, no el cargo de Comfy.Formato: `double`

result.duration

number

Duración de generación reportada por el proveedor, en segundos.Formato: `double`

result.end_time

number

Hora de finalización de la generación reportada por el proveedor, en segundos desde la época Unix. `double` por la misma razón que `start_time`.Formato: `double`

result.prompt

string

El prompt con el que realmente se ejecutó la generación, después de cualquier ampliación del prompt (upsampling).

result.sample

string (uri)

URL firmada para el recurso generado. Router vuelve a alojar el recurso en el almacenamiento de Comfy y reescribe este campo, así que normalmente es una URL alojada por Comfy válida por hasta 24 horas: se firma por 24 horas al generarse y se recupera de una caché de 23 horas, por lo que una consulta posterior puede devolver una con tan solo una hora restante; un nodo hoja cuyo realojamiento no se pudo realizar conserva en su lugar la URL de entrega de corta duración propia de BFL: aproximadamente dos horas para video y aproximadamente diez minutos para imágenes. En cualquier caso, el enlace expira, así que descarga el recurso en lugar de guardar la URL.Formato: `uri`

result.seed

integer

La semilla que utilizó la generación, ya sea suministrada o elegida por el proveedor. Se declara como `int64` porque BFL devuelve semillas superiores a 2^31 (por ejemplo, 2784347701), que un `integer` sin formato genera como un campo de 32 bits en muchos generadores de SDK.Formato: `int64`

result.start_time

number

Hora de inicio de la generación reportada por el proveedor, en segundos desde la época Unix. `double`, no `float`: el espaciado de float32 cerca de un valor de época actual es de ~128 segundos, lo que colapsa todo el lapso de una generación a un único valor decodificado.Formato: `double`

status

string

requerido

Estado de la tarea: Pendiente, Razonando, Generando, Listo, Solicitud moderada, Contenido moderado, Error o Tarea no encontrada.

## Ejemplos

### Entrada
    
    
    {
      "creativity": 1,
      "input_video": "https://example.com/clip.mp4",
      "upscale_factor": 2
    }
    

### Salida
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 29 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/black-forest-labs/video-upscale-v2/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/black-forest-labs/video-upscale-v2/code)

[Video Edit V1](https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/video-edit-v1/code)[VTO V1](https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/vto-v1/code)
