---
url: https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code/
title: Usa Arrow 2.5 Telos Icon Edit con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:50.943824+00:00
---

# Usa Arrow 2.5 Telos Icon Edit con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code/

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

# Usa Arrow 2.5 Telos Icon Edit con Comfy Router

Copiar páginaCopiar página

Llama a quiver/arrow-2.5-telos-icon-edit mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `quiver/arrow-2.5-telos-icon-edit`, ofrecida por Comfy Router desde Quiver. **Entrada:** Texto, Imagen · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `quiver/arrow-2.5-telos-icon-edit` **Endpoint:** `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit`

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
            "quiver/arrow-2.5-telos-icon-edit",
            {
                "prompt": "Add a small lightning bolt to the plug.",
                "svg_source": {
                    "url": "https://example.com/icons/charging-station.svg",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("quiver/arrow-2.5-telos-icon-edit", {
      prompt: "Add a small lightning bolt to the plug.",
      svg_source: {
        url: "https://example.com/icons/charging-station.svg",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Add a small lightning bolt to the plug.\", \"svg_source\": {\"url\":\"https://example.com/icons/charging-station.svg\"}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "quiver/arrow-2.5-telos-icon-edit",
                {
                    "prompt": "Add a small lightning bolt to the plug.",
                    "svg_source": {
                        "url": "https://example.com/icons/charging-station.svg",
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
    const handle = await comfy.models.submit("quiver/arrow-2.5-telos-icon-edit", {
      prompt: "Add a small lightning bolt to the plug.",
      svg_source: {
        url: "https://example.com/icons/charging-station.svg",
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
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Add a small lightning bolt to the plug.\", \"svg_source\": {\"url\":\"https://example.com/icons/charging-station.svg\"}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

allow_styles

boolean

Configúralo en verdadero para que esta solicitud guarde un nuevo estilo reutilizable.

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

model

string

Identificador del modelo para la edición del icono

prompt

string

Instrucción de edición. Omítela cuando envíes el trazo.

reasoning_effort

string

Esfuerzo de razonamiento para la edición (low, medium, high o xhigh). Si lo omites, Quiver usa su valor predeterminado.

references

object[]

Imágenes de referencia opcionales para la edición

references[].base64

string

Carga útil de imagen codificada en Base64

references[].url

string (uri)

URL de la imagen de red. Solo se permiten URLs http/https.Formato: `uri`

sRef

string

Una referencia de estilo guardada de una respuesta anterior de icono

settings

object

Configuraciones de edición opcionales. No envíes temperatura con `arrow-2.5-telos`, que no acepta parámetros de muestreo.

settings.seed

integer

Semilla aleatoria

settings.temperature

number

Temperatura de muestreo

stroke

object

Valores exactos de trazo para aplicar a cada trazo visible. Establece al menos un campo.

stroke.color

string

Color del trazo como valor hexadecimal, por ejemplo #1F2937

stroke.linecap

string

Remate de línea de trazo (butt, redondo o cuadrado)

stroke.linejoin

string

Unión de la línea de trazo (miter, round o bevel)

stroke.width

number

Ancho del trazo

svg_source

object

requerido

Entrada SVG para Quiver AI (URL o base64)

svg_source.base64

string

Payload SVG codificado en Base64

svg_source.url

string (uri)

URL de SVG de Red. Solo se permiten URL http/https.Formato: `uri`

Generado a partir del esquema que el Router sirve en `GET /v2/models/quiver/arrow-2.5-telos-icon-edit/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

changed

boolean

Verdadero cuando la edición cambió el icono

created

integer

requerido

Marca de tiempo Unix de creación

credits

integer

Costo en créditos para los modelos de créditos fijos. Se omite en los modelos con precio por token, que reportan los totales de tokens en usage.Rango: `0` a `…`

id

string

requerido

Identificador único de la edición

reasoning_effort

string

Esfuerzo de razonamiento Quiver aplicado

sRef

string

La referencia de estilo del icono

service_tier

string

Nivel de servicio Quiver aplicado

svg

string

requerido

Marcado SVG sin procesar del icono editado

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
      "prompt": "Add a small lightning bolt to the plug.",
      "svg_source": {
        "url": "https://example.com/icons/charging-station.svg"
      }
    }
    

### Salida
    
    
    {
      "changed": true,
      "created": 1767225600,
      "id": "icon_edit_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\"><path d=\"M7 2h10v20H7z\"/></svg>",
      "usage": {
        "input_tokens": 900,
        "output_tokens": 900,
        "total_tokens": 1800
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code)

[Arrow 2.5 Telos Edit SVG](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-edit-svg/code)[Arrow 2.5 Telos Icon Set](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code)
