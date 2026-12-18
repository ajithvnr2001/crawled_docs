---
url: https://docs.comfy.org/es/development/comfy-router/models/byteplus/waffle-cone-3d/code/
title: Usa Waffle Cone 3D con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:50.220819+00:00
---

# Usa Waffle Cone 3D con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/byteplus/waffle-cone-3d/code/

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

# Usa Waffle Cone 3D con Comfy Router

Copiar páginaCopiar página

Llama a byteplus/waffle-cone-3d mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `byteplus/waffle-cone-3d`, ofrecida por Comfy Router desde BytePlus. **Entrada:** Imagen · **Salida:** 3D

Este modelo solo está disponible en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` y consulta el resultado periódicamente, como hacen los fragmentos de código de abajo. La ruta síncrona (`POST /v2/models/byteplus/waffle-cone-3d`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `byteplus/waffle-cone-3d` **Endpoint:** `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "byteplus/waffle-cone-3d",
                {
                    "content": [
                        {
                            "image_url": {
                                "url": "https://example.invalid/seed3d-3.0/front.png",
                            },
                            "role": "front_view",
                            "type": "image_url",
                        },
                    ],
                    "file_format": "glb",
                    "geometry_quality": "high",
                    "texture": True,
                    "texture_resolution": "4k",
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
    const handle = await comfy.models.submit("byteplus/waffle-cone-3d", {
      content: [
        {
          image_url: {
            url: "https://example.invalid/seed3d-3.0/front.png",
          },
          role: "front_view",
          type: "image_url",
        },
      ],
      file_format: "glb",
      geometry_quality: "high",
      texture: true,
      texture_resolution: "4k",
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
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"image_url\":{\"url\":\"https://example.invalid/seed3d-3.0/front.png\"},\"role\":\"front_view\",\"type\":\"image_url\"}], \"file_format\": \"glb\", \"geometry_quality\": \"high\", \"texture\": true, \"texture_resolution\": \"4k\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

content

object[]

requerido

Imágenes de referencia de un objeto. Coloca primero la vista frontal; agrega vistas trasera y laterales para mejorar las partes que la vista frontal no puede mostrar.

content[].image_url

object

content[].image_url.url

string

requerido

Una URL http(s) o una URL de datos base64 de la imagen.

content[].role

string

La vista que muestra la imagen: front_view, back_view, left_view, right_view, top_view o bottom_view.

content[].type

string

requerido

Tipo de contenido. Usa image_url.

file_format

string

Formato de salida, uno de glb, obj, fbx, usd, usdz, 3mf o stl. stl es solo para modelos sin textura.

geometry_detail

string

En high, xhigh y ultra, si favorecer superficies más suaves o el detalle fino de la superficie.

geometry_quality

string

Nivel de detalle de geometría: low, medium, high, xhigh o ultra. Cada nivel usa una cantidad fija de tokens.

model

string

ID del modelo. El router lo completa a partir de la ruta.

preserve_uv

boolean

Indica si se conserva la disposición UV existente.

texture

boolean

Indica si se deben generar texturas PBR. Establece false para una malla sin textura.

texture_resolution

string

Resolución de textura, 4k (predeterminado) u 8k.

Generado a partir del esquema que el Router sirve en `GET /v2/models/byteplus/waffle-cone-3d/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

content

object

content.file_url

string

URL del archivo zip que contiene el archivo del modelo y sus mapas de textura.

created_at

integer

id

string

ID de tarea.

model

string

ID del modelo.

status

string

Estado de la tarea. Una tarea finalizada aparece como succeeded.

updated_at

integer

usage

object

usage.completion_tokens

integer

usage.total_tokens

integer

## Ejemplos

### Entrada
    
    
    {
      "content": [
        {
          "image_url": {
            "url": "https://example.invalid/seed3d-3.0/front.png"
          },
          "role": "front_view",
          "type": "image_url"
        }
      ],
      "file_format": "glb",
      "geometry_quality": "high",
      "texture": true,
      "texture_resolution": "4k"
    }
    

### Salida
    
    
    {
      "content": {
        "file_url": "https://example.invalid/seed3d-3.0/result.zip"
      },
      "created_at": 1796745600,
      "id": "cgt-20261208000000-abcde",
      "model": "waffle-cone-3d",
      "status": "succeeded",
      "updated_at": 1796746000,
      "usage": {
        "completion_tokens": 58000,
        "total_tokens": 58000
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/byteplus/waffle-cone-3d/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/byteplus/waffle-cone-3d/code)

[Seedream 5.5 261028](https://docs.comfy.org/es/development/comfy-router/models/byteplus/seedream-5-5-261028/code)[Omnihuman 2.0](https://docs.comfy.org/es/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)
