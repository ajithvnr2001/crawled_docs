---
url: https://docs.comfy.org/es/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/
title: Usa Comfy Tatami Text To Material con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:51:54.620660+00:00
---

# Usa Comfy Tatami Text To Material con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/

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



Comfy Cloud

# Usa Comfy Tatami Text To Material con Comfy Router

Copiar páginaCopiar página

Llama a comfy-cloud/comfy-tatami-text-to-material mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `comfy-cloud/comfy-tatami-text-to-material`, ofrecida por Comfy Router desde Comfy Cloud. **Entrada:** Texto · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `comfy-cloud/comfy-tatami-text-to-material` **Endpoint:** `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material`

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
            "comfy-cloud/comfy-tatami-text-to-material",
            {
                "prompt": "Weathered red brick with pale mortar",
                "seed": 42,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "comfy-cloud/comfy-tatami-text-to-material",
                {
                    "prompt": "Weathered red brick with pale mortar",
                    "seed": 42,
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
    const handle = await comfy.models.submit("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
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
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

prompt

string

requerido

Describe el material y el detalle de su superficie. Incluye al menos un carácter que no sea un espacio.

seed

integer

predeterminado:"42"

Semilla de 64 bits sin signo para generar la textura de origen. En las solicitudes en cola, usa un valor entre 0 y 9007199254740991 para conservar la semilla exacta.Rango: `0` a `…`

Generado a partir del esquema que el Router sirve en `GET /v2/models/comfy-cloud/comfy-tatami-text-to-material/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

output_urls

object

requerido

output_urls.ao

string (uri)

requerido

Oclusión ambiental.Formato: `uri`

output_urls.basecolor

string (uri)

requerido

Color base sin iluminación.Formato: `uri`

output_urls.height

string (uri)

requerido

Altura de la superficie como PNG de 16 bits.Formato: `uri`

output_urls.normal

string (uri)

requerido

Normales de la superficie.Formato: `uri`

output_urls.roughness

string (uri)

requerido

Rugosidad de la superficie.Formato: `uri`

output_urls.texture

string (uri)

requerido

Textura de origen generada a partir del prompt.Formato: `uri`

progress

number

Progreso informado por el flujo de trabajo, cuando está disponible.

status

string

requerido

Posibles valores: `completed`

task_id

string

requerido

Identificador de la tarea completada.

## Ejemplos

### Entrada
    
    
    {
      "prompt": "Weathered red brick with pale mortar",
      "seed": 42
    }
    

### Salida
    
    
    {
      "output_urls": {
        "ao": "https://example.invalid/material/ao.png",
        "basecolor": "https://example.invalid/material/basecolor.png",
        "height": "https://example.invalid/material/height.png",
        "normal": "https://example.invalid/material/normal.png",
        "roughness": "https://example.invalid/material/roughness.png",
        "texture": "https://example.invalid/material/texture.png"
      },
      "progress": 100,
      "status": "completed",
      "task_id": "tok_synthetic_1"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 22 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code)

[Comfy Tatami Image To Material](https://docs.comfy.org/es/development/comfy-router/models/comfy-cloud/comfy-tatami-image-to-material/code)[Eleven Multilingual V2](https://docs.comfy.org/es/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)
