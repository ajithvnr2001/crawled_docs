---
url: https://docs.comfy.org/es/development/comfy-router/models/meta/muse-image-1-0/code/
title: Usa Muse Image 1.0 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-30T14:56:33.880043+00:00
---

# Usa Muse Image 1.0 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/meta/muse-image-1-0/code/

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



Meta

# Usa Muse Image 1.0 con Comfy Router

Copiar páginaCopiar página

Llama a meta/muse-image-1.0 mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `meta/muse-image-1.0`, ofrecida por Comfy Router desde Meta. **Entrada:** Texto, Imagen · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `meta/muse-image-1.0` **Endpoint:** `POST https://api.comfy.org/v2/models/meta/muse-image-1.0`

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
            "meta/muse-image-1.0",
            {
                "n": 1,
                "prompt": "A red fox sitting in fresh snow, soft morning light",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("meta/muse-image-1.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meta/muse-image-1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/meta/muse-image-1.0/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "meta/muse-image-1.0",
                {
                    "n": 1,
                    "prompt": "A red fox sitting in fresh snow, soft morning light",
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
    const handle = await comfy.models.submit("meta/muse-image-1.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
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
    curl https://api.comfy.org/v2/models/meta/muse-image-1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meta/muse-image-1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/meta/muse-image-1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

model

string

ID del modelo, muse-image-1.0 o muse-image-2.0. En la ruta de Comfy Router se toma de la ruta y puede omitirse

moderation

string

Nivel de moderación del pipeline de seguridad: auto, low o none. none requiere acceso por aplicación

n

integer

predeterminado:"1"

Número de imágenes que se generarán. Rango 1-10, el valor predeterminado es 1Rango: `1` a `10`

output_format

string

Tipo de archivo solicitado para las imágenes generadas: png, jpeg o webp. El valor predeterminado es webp

prompt

string

requerido

Descripción en texto de las imágenes que se generarán

reasoning_strength

string

Cuánto razonamiento aplica el generador de imágenes antes de producir la imagen: low o high. El valor predeterminado es high

response_format

string

Formato de las imágenes devueltas: url o b64_json. El valor predeterminado es b64_json. muse-image-2.0 solo acepta b64_json

size

string

Forma de imagen solicitada como width x height (p. ej., 1024x1024). El valor solo establece la relación de aspecto; la imagen se produce con la resolución de salida fija propia del generador

tool_enablement

object

Controles por herramienta para el planificador del generador de imágenes. Omítelo para mantener el valor predeterminado (todas las herramientas disponibles)

tool_enablement.enable_image_search

boolean

Si el generador de imágenes puede buscar referencias visuales en la web. false lo desactiva

tool_enablement.enable_shell

boolean

Si el generador de imágenes puede ejecutar código para crear diseños y gráficos. false lo desactiva

tool_enablement.enable_web_search

boolean

Si el generador de imágenes puede buscar datos en la web. false lo desactiva

user

string

Un identificador estable del usuario final que ayuda a detectar y mitigar el abuso

images

object[]

Imágenes que se editarán. Cada elemento tiene image_url, la URL o la URL de datos base64 de una imagen de entrada. Omítelo para generar

images[].image_url

string

La URL o la URL de datos base64 de una imagen de entrada

Generado a partir del esquema que el Router sirve en `GET /v2/models/meta/muse-image-1.0/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

background

string

Configuración del fondo de las imágenes generadas. Siempre opaque

created

integer

requerido

Marca de tiempo Unix (segundos) del momento en que se crearon las imágenes

data

object[]

requerido

Array de imágenes generadas, una entrada por imagen

data[].b64_json

string

Datos de imagen codificados en Base64. Se devuelven cuando response_format es b64_json

data[].revised_prompt

string

Prompt revisado utilizado para la imagen

data[].url

string

URL firmada temporal de la imagen generada. Se devuelve cuando response_format es url

output_format

string

Tipo de archivo de las imágenes generadas

usage

object

Uso de tokens de la solicitud, informado solo como referencia

usage.input_tokens

integer

Número de tokens de entrada

usage.input_tokens_details

object

Desglose de los tokens de entrada por modalidad

usage.input_tokens_details.image_tokens

integer

Número de tokens de imagen en la entrada

usage.input_tokens_details.text_tokens

integer

Número de tokens de texto en la entrada

usage.output_tokens

integer

Número de tokens de salida

usage.total_tokens

integer

Número total de tokens

## Ejemplos

### Entrada
    
    
    {
      "n": 1,
      "prompt": "A red fox sitting in fresh snow, soft morning light"
    }
    

### Salida
    
    
    {
      "created": 1797465600,
      "data": [
        {
          "b64_json": "UklGRiQAAABXRUJQVlA4IBgAAAAwAQCdASoBAAEAAwA0JaQAA3AA/vuUAAA="
        }
      ],
      "output_format": "webp"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 30 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/meta/muse-image-1-0/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/meta/muse-image-1-0/code)

[Video To Motion](https://docs.comfy.org/es/development/comfy-router/models/meshy/video-to-motion/code)[Muse Image 2.0](https://docs.comfy.org/es/development/comfy-router/models/meta/muse-image-2-0/code)
