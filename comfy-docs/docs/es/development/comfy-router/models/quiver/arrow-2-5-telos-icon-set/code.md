---
url: https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code/
title: Usa Arrow 2.5 Telos Icon Set con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:51.205296+00:00
---

# Usa Arrow 2.5 Telos Icon Set con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code/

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

# Usa Arrow 2.5 Telos Icon Set con Comfy Router

Copiar páginaCopiar página

Llama a quiver/arrow-2.5-telos-icon-set mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `quiver/arrow-2.5-telos-icon-set`, ofrecida por Comfy Router desde Quiver. **Entrada:** Texto, Imagen · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `quiver/arrow-2.5-telos-icon-set` **Endpoint:** `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set`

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
            "quiver/arrow-2.5-telos-icon-set",
            {
                "style": {
                    "prompt": "Rounded line icons with a 2 px stroke.",
                },
                "subjects": [
                    {
                        "text": "charging station",
                    },
                    {
                        "text": "solar panel",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("quiver/arrow-2.5-telos-icon-set", {
      style: {
        prompt: "Rounded line icons with a 2 px stroke.",
      },
      subjects: [
        {
          text: "charging station",
        },
        {
          text: "solar panel",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"style\": {\"prompt\":\"Rounded line icons with a 2 px stroke.\"}, \"subjects\": [{\"text\":\"charging station\"},{\"text\":\"solar panel\"}]}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "quiver/arrow-2.5-telos-icon-set",
                {
                    "style": {
                        "prompt": "Rounded line icons with a 2 px stroke.",
                    },
                    "subjects": [
                        {
                            "text": "charging station",
                        },
                        {
                            "text": "solar panel",
                        },
                    ],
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
    const handle = await comfy.models.submit("quiver/arrow-2.5-telos-icon-set", {
      style: {
        prompt: "Rounded line icons with a 2 px stroke.",
      },
      subjects: [
        {
          text: "charging station",
        },
        {
          text: "solar panel",
        },
      ],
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
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"style\": {\"prompt\":\"Rounded line icons with a 2 px stroke.\"}, \"subjects\": [{\"text\":\"charging station\"},{\"text\":\"solar panel\"}]}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

allow_styles

boolean

Establece en true para permitir que esta solicitud guarde un nuevo estilo reutilizable. La respuesta devuelve entonces su sRef.

attributes

object

Atributos raíz SVG opcionales para el resultado.

attributes.viewBox

object

El viewBox de la raíz del SVG resultante.

attributes.viewBox.height

number

Alto del viewBox.

attributes.viewBox.minX

number

Coordenada x mínima del viewBox.

attributes.viewBox.minY

number

Coordenada y mínima del viewBox.

attributes.viewBox.width

number

Ancho del viewBox.

auto_crop

boolean

Recorta cada icono a su elemento principal

model

string

Identificador de modelo para la generación de iconos

reasoning_effort

string

Esfuerzo de razonamiento para la generación (`low`, `medium`, `high` o `xhigh`). Si lo omites, Quiver usa su valor predeterminado.

sRef

string

Una referencia de estilo guardada de una respuesta de icono anterior. Envía esta o el estilo.

settings

object

Configuraciones de generación opcionales. No envíes temperature, top_p ni presence_penalty con `arrow-2.5-telos`, que no acepta parámetros de muestreo.

settings.aspect_ratio

string

Relación de aspecto de los iconos

settings.instructions

string

Orientación adicional para los iconos

settings.max_output_tokens

integer

Número máximo de tokens de salida

settings.presence_penalty

number

Penalización por tokens ya presentes en la salida anterior

settings.seed

integer

Semilla aleatoria

settings.temperature

number

Temperatura de muestreo

settings.top_p

number

Probabilidad de muestreo de núcleo

style

object

El estilo del conjunto de iconos. Envía esto o sRef.

style.attributes

object

Valores de estilo exactos opcionales

style.attributes.colors

string[]

Colores que usan los iconos

style.attributes.line_cap

string

Remate de línea de trazo (butt, redondo o cuadrado)

style.attributes.outline_solid

string

Iconos de contorno o sólidos (outline or solid)

style.attributes.stroke_width

number

Ancho del trazo

style.attributes.viewbox_size

integer

Tamaño del viewBox cuadrado del icono

style.prompt

string

Descripción textual del estilo del icono

style.references

object[]

Imágenes de referencia opcionales para el estilo

style.references[].base64

string

Carga útil de imagen codificada en Base64

style.references[].url

string (uri)

URL de la imagen de red. Solo se permiten URLs http/https.Formato: `uri`

subjects

object[]

requerido

Los iconos a generar, un SVG por cada sujeto

subjects[].image

object

Entrada de imagen para Quiver AI (URL o base64)

subjects[].image.base64

string

Carga útil de imagen codificada en Base64

subjects[].image.url

string (uri)

URL de la imagen de red. Solo se permiten URLs http/https.Formato: `uri`

subjects[].text

string

requerido

El tema del icono. Cada tema de un conjunto debe tener texto único.

Generado a partir del esquema que el Router sirve en `GET /v2/models/quiver/arrow-2.5-telos-icon-set/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

created

integer

requerido

Marca de tiempo Unix de creación

credits

integer

Costo en créditos para los modelos de créditos fijos. Se omite en los modelos con precio por token, que reportan los totales de tokens en usage.Rango: `0` a `…`

data

object[]

requerido

Un documento para cada asunto. Un asunto que falló tiene estado Fallido.

data[].artwork_id

string

Identificador del icono generado

data[].mime_type

string

Tipo MIME de la salida

data[].status

string

Completado o fallido

data[].subject

string

requerido

El texto del asunto del icono

data[].svg

string

requerido

Marcado SVG sin procesar

id

string

requerido

Identificador único para la generación

reasoning_effort

string

Esfuerzo de razonamiento Quiver aplicado

sRef

string

La referencia de estilo del conjunto. Envíala más tarde en una solicitud para reutilizar el estilo.

service_tier

string

Nivel de servicio Quiver aplicado

style_created

boolean

Verdadero cuando esta solicitud guardó un estilo nuevo

usage

object

Totales de tokens de la solicitud. `input_tokens_details` proporciona los tokens de entrada en caché y los tokens de escritura en caché, que tienen sus propias tarifas.

usage.input_tokens

integer

Recuento de tokens de entradaRango: `0` a `…`

usage.input_tokens_details

object

usage.input_tokens_details.cache_write_tokens

integer

Tokens de entrada escritos en la cachéRango: `0` a `…`

usage.input_tokens_details.cached_tokens

integer

Tokens de entrada leídos desde la cachéRango: `0` a `…`

usage.output_tokens

integer

Recuento de tokens de salida, incluidos los tokens de razonamientoRango: `0` a `…`

usage.output_tokens_details

object

usage.output_tokens_details.reasoning_tokens

integer

Tokens de razonamiento, ya contados en output_tokensRango: `0` a `…`

usage.total_tokens

integer

Recuento total de tokensRango: `0` a `…`

## Ejemplos

### Entrada
    
    
    {
      "style": {
        "prompt": "Rounded line icons with a 2 px stroke."
      },
      "subjects": [
        {
          "text": "charging station"
        },
        {
          "text": "solar panel"
        }
      ]
    }
    

### Salida
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "artwork_id": "art_01",
          "mime_type": "image/svg+xml",
          "status": "completed",
          "subject": "charging station",
          "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\"><path d=\"M7 2h10v20H7z\"/></svg>"
        }
      ],
      "id": "icon_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "sRef": null,
      "style_created": false,
      "usage": {
        "input_tokens": 1200,
        "input_tokens_details": {
          "cache_write_tokens": 0,
          "cached_tokens": 0
        },
        "output_tokens": 2000,
        "total_tokens": 3200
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code)

[Arrow 2.5 Telos Icon Edit](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code)[Arrow 2.5 Telos Image To SVG](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code)
