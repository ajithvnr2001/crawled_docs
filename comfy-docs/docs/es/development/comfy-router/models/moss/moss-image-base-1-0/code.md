---
url: https://docs.comfy.org/es/development/comfy-router/models/moss/moss-image-base-1-0/code/
title: Usa Moss Image Base 1.0 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:00:20.610047+00:00
---

# Usa Moss Image Base 1.0 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/moss/moss-image-base-1-0/code/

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



Moss

# Usa Moss Image Base 1.0 con Comfy Router

Copiar páginaCopiar página

Llama a moss/moss-image-base-1.0 mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `moss/moss-image-base-1.0`, ofrecida por Comfy Router desde Moss. **Entrada:** Texto · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `moss/moss-image-base-1.0` **Endpoint:** `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0`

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
            "moss/moss-image-base-1.0",
            {
                "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                "size": "1024x1024",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "moss/moss-image-base-1.0",
                {
                    "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                    "size": "1024x1024",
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
    const handle = await comfy.models.submit("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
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
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

guidance_scale

number

Escala de guía, de 0 a 10.

model

string

ID del modelo, moss-image-base-1.0 o moss-image-sft-1.0, o un ID de snapshot (moss-image-base-1.0-2026-10-09, moss-image-sft-1.0-2026-10-09). En la ruta de Comfy Router se obtiene de la ruta y puede omitirse; Comfy Router solo ofrece los dos ID estables.

n

integer

Número de imágenes a generar. Solo se admite 1.

negative_prompt

string

Contenido que no debe aparecer en la imagen, como máximo 4,000 caracteres.

num_inference_steps

integer

Número de pasos de inferencia, de 1 a 100.

output_watermark

object

Ajustes de la marca de agua visible. La marca de agua queda activada cuando se omite.

output_watermark.enabled

boolean

Establézcalo en false para desactivar la marca de agua visible.

prompt

string

requerido

Descripción de texto de la imagen, como máximo 4,000 caracteres. Para layout-to-image, el JSON de diseño (summary, items con bbox, bbox_format yxyx y bbox_coord_space abs_centralized) serializado como cadena.

prompt_enhance

boolean

Mejora el prompt antes de generar la imagen. El valor predeterminado es false. Cuando es true, la solicitud también factura el precio de mejora del prompt.

response_format

string

Formato de la imagen devuelta. Solo se admite url.

seed

integer

Semilla aleatoria, de 0 a 2^53-1. Se genera al azar cuando se omite.Formato: `int64`

size

string

Tamaño de la imagen como widthxheight. El valor predeterminado es 1024x1024. Cada lado está entre 256 y 2048, es múltiplo de 16, y el total de píxeles es como máximo 2097152. Una imagen de hasta 1048576 píxeles se factura al precio 1K; una imagen mayor se factura al precio 2K.

Generado a partir del esquema que el Router sirve en `GET /v2/models/moss/moss-image-base-1.0/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

created

integer

requerido

Marca de tiempo Unix (segundos) del momento en que se creó la imagen.

data

object[]

requerido

Array de imágenes generadas, una entrada por imagen

data[].url

string

URL temporal de la imagen generada.

usage

object

requerido

El uso de generación de imágenes que fija el precio.

usage.generated_images

integer

requerido

Número de imágenes generadas.

usage.output_height

integer

requerido

Altura de la imagen en píxeles.

usage.output_width

integer

requerido

Ancho de la imagen en píxeles.

## Ejemplos

### Entrada
    
    
    {
      "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      "size": "1024x1024"
    }
    

### Salida
    
    
    {
      "created": 1792380763,
      "data": [
        {
          "url": "https://example.com/generated-image.png"
        }
      ],
      "usage": {
        "generated_images": 1,
        "output_height": 1024,
        "output_width": 1024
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/moss/moss-image-base-1-0/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/moss/moss-image-base-1-0/code)

[MiniMax H3](https://docs.comfy.org/es/development/comfy-router/models/minimax/minimax-h3/code)[Moss Image Sft 1.0](https://docs.comfy.org/es/development/comfy-router/models/moss/moss-image-sft-1-0/code)
