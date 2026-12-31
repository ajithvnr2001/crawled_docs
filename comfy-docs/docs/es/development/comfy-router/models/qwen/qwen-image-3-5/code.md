---
url: https://docs.comfy.org/es/development/comfy-router/models/qwen/qwen-image-3-5/code/
title: Usa Qwen Image 3.5 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:47.824380+00:00
---

# Usa Qwen Image 3.5 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/qwen/qwen-image-3-5/code/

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



Qwen

# Usa Qwen Image 3.5 con Comfy Router

Copiar páginaCopiar página

Llama a qwen/qwen-image-3.5 mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `qwen/qwen-image-3.5`, ofrecida por Comfy Router desde Qwen. **Entrada:** Texto, Imagen · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `qwen/qwen-image-3.5` **Endpoint:** `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5`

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
            "qwen/qwen-image-3.5",
            {
                "input": {
                    "messages": [
                        {
                            "content": [
                                {
                                    "text": "A single red maple leaf on a plain white background.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("qwen/qwen-image-3.5", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "qwen/qwen-image-3.5",
                {
                    "input": {
                        "messages": [
                            {
                                "content": [
                                    {
                                        "text": "A single red maple leaf on a plain white background.",
                                    },
                                ],
                                "role": "user",
                            },
                        ],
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
    const handle = await comfy.models.submit("qwen/qwen-image-3.5", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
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
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

input

object

requerido

El objeto de entrada que contiene el mensaje de la solicitud

input.messages

object[]

requerido

Los mensajes de la solicitud. El arreglo debe contener exactamente un mensaje de user. Para la edición iterativa, incluye en ese mensaje la imagen de salida anterior y las nuevas instrucciones

input.messages[].content

object[]

requerido

El contenido del mensaje. Texto a imagen contiene un objeto de texto. La edición de imágenes contiene de 1 a 10 objetos de imagen y un objeto de texto

input.messages[].content[].image

string

La URL o el URI de datos Base64 de una imagen de entrada. El orden de las imágenes en el arreglo es el número de imagen que debes usar en el prompt

input.messages[].content[].text

string

El prompt que describe la imagen que se va a generar o la edición que se va a realizar

input.messages[].role

string

requerido

El rol del remitente del mensaje. Debe establecerse en userPosibles valores: `user`

model

string

El ID del modelo, qwen-image-3.5. Comfy Router lo completa a partir de la ruta, así que quien llama a Router lo omite

parameters

object

Parámetros adicionales para controlar la generación de imágenes

parameters.consistent_edit

boolean

predeterminado:"false"

Indica si se habilita la edición iterativa, que conserva las áreas fuera de la edición solicitada. Necesita una imagen de referencia y usa la primera imagen como base. No se puede combinar con force_rgba cuando la solicitud tiene una imagen de entrada. El valor predeterminado es false

parameters.enable_thinking

boolean

predeterminado:"true"

Indica si se habilita el razonamiento durante la reescritura del prompt. El razonamiento puede mejorar la calidad de la imagen, pero aumenta el tiempo de generación. Solo se aplica cuando prompt_extend es true. El valor predeterminado es true

parameters.force_rgba

boolean

predeterminado:"false"

Indica si se devuelve una imagen RGBA con canal alfa. No se puede combinar con consistent_edit cuando la solicitud tiene una imagen de entrada. El valor predeterminado es false

parameters.n

integer

predeterminado:"1"

El número de imágenes de salida. Rango 1-6, por defecto es 1Rango: `1` a `6`

parameters.prompt_extend

boolean

predeterminado:"true"

Indica si se habilita la reescritura del prompt. El valor predeterminado es true

parameters.prompt_extend_mode

string

predeterminado:"\"agent\""

El método de reescritura del prompt: agent (predeterminado) o direct. Ambos admiten generación y edición. Solo se aplica cuando prompt_extend es truePosibles valores: `direct`, `agent`

parameters.seed

integer

Semilla de número aleatorio para controlar la aleatoriedad. Rango [0, 2147483647]Rango: `0` a `2147483647`

parameters.size

string

La resolución de la imagen de salida en el formato ancho _alto, por ejemplo 1024_ 1024\. El área de píxeles es de al menos 262144 (512 _512). El máximo es 6553600 (2560_ 2560) para texto a imagen y 4194304 (2048*2048) para edición. La relación de aspecto va de 1:8 a 8:1. Si no se especifica, el modelo selecciona una resolución según el prompt. Una salida de hasta 2250000 píxeles se cobra al precio de 1K, y una salida mayor se cobra al precio de 2K

parameters.watermark

boolean

predeterminado:"false"

Indica si se agrega una marca de agua visible. El valor predeterminado es false

Generado a partir del esquema que el Router sirve en `GET /v2/models/qwen/qwen-image-3.5/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

code

string

El código de error de la solicitud fallida (no se devuelve si la solicitud es exitosa)

message

string

Información detallada acerca de la solicitud fallida (no se devuelve si la solicitud tiene éxito)

output

object

Contiene los resultados de generación del modelo

output.choices

object[]

La lista de opciones de resultado

output.choices[].finish_reason

string

El motivo por el que se detuvo la tarea. El valor es Detener cuando la tarea se completa con normalidad.

output.choices[].message

object

El mensaje que devuelve el modelo

output.choices[].message.content

object[]

El contenido del mensaje que contiene la información de la imagen generada

output.choices[].message.content[].image

string

La URL de la imagen generada en formato PNG. El enlace es válido por 24 horas.

output.choices[].message.content[].text

string

Un elemento textual que se devuelve en lugar de una imagen. Un elemento que solo incluye este campo no produjo NINGÚN recurso, así que quien llama determina la finalización a partir de `image` y no de la presencia de un elemento de contenido

output.choices[].message.role

string

El rol del mensaje. Fijado como assistant

request_id

string

Identificador único de solicitud

usage

object

El uso de recursos de esta llamada. Solo se devuelve en caso de éxito.

usage.height

integer

El alto en píxeles de la imagen de salida, en modelos cuyo uso lo reporta en lugar de output_height

usage.image_count

integer

La cantidad de imágenes de salida devueltas, en los modelos cuyo uso reporta un conteo de imágenes fijo en lugar de output_image_count

usage.input_image_count

integer

El número de imágenes de entrada en la solicitud. Devuelve 0 para texto a imagen

usage.input_image_type

string

El nivel de facturación de la imagen de entrada, qima_input_1k o qima_input_2k, determinado por el área de píxeles de la resolución de salida

usage.output_height

integer

El alto de la imagen de salida final en píxeles

usage.output_image_count

integer

El número real de imágenes de salida devueltas

usage.output_image_type

string

El nivel de facturación de la imagen de salida, qima_output_1k o qima_output_2k, determinado por el área en píxeles de la resolución de salida

usage.output_width

integer

El ancho de la imagen de salida final en píxeles

usage.width

integer

El ancho de la imagen de salida en píxeles, en los modelos cuya información de uso lo reporta en lugar de output_width

## Ejemplos

### Entrada
    
    
    {
      "input": {
        "messages": [
          {
            "content": [
              {
                "text": "A single red maple leaf on a plain white background."
              }
            ],
            "role": "user"
          }
        ]
      }
    }
    

### Salida
    
    
    {
      "output": {
        "choices": [
          {
            "finish_reason": "stop",
            "message": {
              "content": [
                {
                  "image": "https://example.invalid/qwen/generated.png"
                }
              ],
              "role": "assistant"
            }
          }
        ]
      },
      "request_id": "9f2c1b3a-5d4e-4a67-8b90-1c2d3e4f5a6b",
      "usage": {
        "input_image_count": 0,
        "output_height": 512,
        "output_image_count": 1,
        "output_image_type": "qima_output_1k",
        "output_width": 512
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

Última modificación el 30 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/qwen/qwen-image-3-5/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/qwen/qwen-image-3-5/code)

[Qwen Image 3.0](https://docs.comfy.org/es/development/comfy-router/models/qwen/qwen-image-3-0/code)[Images Vectorize](https://docs.comfy.org/es/development/comfy-router/models/recraft/images-vectorize/code)
