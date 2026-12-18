---
url: https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code/
title: Usa Arrow 2.5 Telos Image To SVG con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:51.669837+00:00
---

# Usa Arrow 2.5 Telos Image To SVG con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code/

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



Quiver

# Usa Arrow 2.5 Telos Image To SVG con Comfy Router

Copiar páginaCopiar página

Llama a quiver/arrow-2.5-telos-image-to-svg mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `quiver/arrow-2.5-telos-image-to-svg`, ofrecida por Comfy Router desde Quiver. **Entrada:** Imagen · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `quiver/arrow-2.5-telos-image-to-svg` **Endpoint:** `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-image-to-svg`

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
            "quiver/arrow-2.5-telos-image-to-svg",
            {
                "image": {
                    "url": "https://example.com/logo.png",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("quiver/arrow-2.5-telos-image-to-svg", {
      image: {
        url: "https://example.com/logo.png",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-image-to-svg \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": {\"url\":\"https://example.com/logo.png\"}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-image-to-svg/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "quiver/arrow-2.5-telos-image-to-svg",
                {
                    "image": {
                        "url": "https://example.com/logo.png",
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
    const handle = await comfy.models.submit("quiver/arrow-2.5-telos-image-to-svg", {
      image: {
        url: "https://example.com/logo.png",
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
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-image-to-svg/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": {\"url\":\"https://example.com/logo.png\"}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-image-to-svg/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-image-to-svg/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

auto_crop

boolean

predeterminado:"false"

Recorte automático de la imagen al sujeto dominante antes de la vectorización

image

object

requerido

Entrada de imagen para Quiver AI (URL o base64)

image.base64

string

Carga útil de imagen codificada en Base64

image.url

string (uri)

URL de la imagen de red. Solo se permiten URLs http/https.Formato: `uri`

max_output_tokens

integer

Número máximo de tokens de salidaRango: `1` a `131072`

model

string

Identificador del modelo para la vectorización de SVG

presence_penalty

number

predeterminado:"0"

Penalización por tokens ya presentes en la salida anteriorRango: `-2` a `2`

stream

boolean

predeterminado:"false"

Habilitar la transmisión de Server-Sent Events

target_size

integer

Objetivo cuadrado de redimensionado en píxelesRango: `128` a `4096`

temperature

number

predeterminado:"1"

Temperatura de muestreoRango: `0` a `2`

top_p

number

predeterminado:"1"

Probabilidad de muestreo de núcleoRango: `0` a `1`

Generado a partir del esquema que el Router sirve en `GET /v2/models/quiver/arrow-2.5-telos-image-to-svg/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

created

integer

requerido

Marca de tiempo Unix de creación

credits

integer

Costo en créditos para modelos de crédito fijo como arrow-1.1. Se omite en modelos con precio por token como arrow-2, que reportan totales de tokens medidos en usage.Rango: `0` a `…`

data

object[]

requerido

data[].mime_type

string

requerido

Tipo MIME de la salidaPosibles valores: `image/svg+xml`

data[].svg

string

requerido

Marcado SVG sin procesar

id

string

requerido

Identificador único para la generación

usage

object

Los totales de tokens para modelos con precio por token, como arrow-2. Los modelos de créditos fijos pueden reportar ceros aquí.

usage.input_tokens

integer

Cantidad de tokens de entrada para modelos con precio por token.Rango: `0` a `…`

usage.output_tokens

integer

Conteo de tokens de salida para modelos con precio por token.Rango: `0` a `…`

usage.total_tokens

integer

Recuento total de tokens para modelos con precio por token.Rango: `0` a `…`

## Ejemplos

### Entrada
    
    
    {
      "image": {
        "url": "https://example.com/logo.png"
      }
    }
    

### Salida
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "mime_type": "image/svg+xml",
          "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 64 64\"><path d=\"M32 4 44 28 60 30 48 42 52 60 32 50 12 60 16 42 4 30 20 28Z\"/></svg>"
        }
      ],
      "id": "svg_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "usage": {
        "input_tokens": 180,
        "output_tokens": 240,
        "total_tokens": 420
      }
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code)

[Arrow 2.5 Telos Icon Set](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code)[Arrow 2.5 Telos](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos/code)
