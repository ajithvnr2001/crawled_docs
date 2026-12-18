---
url: https://docs.comfy.org/es/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/
title: Usa Gemini Decision 2 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:50.122133+00:00
---

# Usa Gemini Decision 2 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/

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



Gemini Decisions

# Usa Gemini Decision 2 con Comfy Router

Copiar páginaCopiar página

Llama a gemini-decisions/gemini-decision-2 mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `gemini-decisions/gemini-decision-2`, ofrecida por Comfy Router desde Gemini Decisions. **Entrada:** Texto, Imagen, Audio, Video · **Salida:** Texto

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `gemini-decisions/gemini-decision-2` **Endpoint:** `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2`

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
            "gemini-decisions/gemini-decision-2",
            {
                "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                "questions": {
                    "area": {
                        "criteria": {
                            "billing": "Payments, credits or invoices",
                            "export": "Rendering or exporting files",
                        },
                        "instructions": "Which product area is affected?",
                        "type": "choice",
                    },
                    "blocked": {
                        "instructions": "Is the customer unable to complete their work without a workaround?",
                        "type": "noul",
                    },
                    "impact": {
                        "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                        "instructions": "How much does this issue affect the customer's work?",
                        "type": "score",
                    },
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "gemini-decisions/gemini-decision-2",
                {
                    "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                    "questions": {
                        "area": {
                            "criteria": {
                                "billing": "Payments, credits or invoices",
                                "export": "Rendering or exporting files",
                            },
                            "instructions": "Which product area is affected?",
                            "type": "choice",
                        },
                        "blocked": {
                            "instructions": "Is the customer unable to complete their work without a workaround?",
                            "type": "noul",
                        },
                        "impact": {
                            "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                            "instructions": "How much does this issue affect the customer's work?",
                            "type": "score",
                        },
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
    const handle = await comfy.models.submit("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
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
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

input

object

requerido

La entrada compartida. Una cadena, un bloque de contenido o un arreglo de bloques de contenido (texto, imagen, audio, video, documento)

model

string

Nombre del modelo: ‘gemini-decision-1’ o ‘gemini-decision-2’. En la ruta de Comfy Router se toma del path y puede omitirse; Comfy Router solo sirve gemini-decision-2

questions

object

requerido

1-1,000 preguntas con nombre. Cada clave se convierte en la clave correspondiente en answers

Generado a partir del esquema que el Router sirve en `GET /v2/models/gemini-decisions/gemini-decision-2/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

answers

object

Una respuesta por pregunta, indexada por el nombre de la pregunta

usage

object

Uso de tokens de una solicitud de decisión

usage.input_tokens_by_modality

object[]

Recuento de tokens para una modalidad.

usage.input_tokens_by_modality[].modality

string

Uno de `text`, `image`, `audio`, `video`, `document`.

usage.input_tokens_by_modality[].tokens

integer

usage.total_input_tokens

integer

Tokens de entrada leídos para esta solicitud: la entrada compartida una vez, más cada pregunta. Facturación por token de entradaFormato: `int64`

usage.total_output_tokens

integer

Siempre 0Formato: `int64`

usage.total_tokens

integer

Formato: `int64`

## Ejemplos

### Entrada
    
    
    {
      "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
      "questions": {
        "area": {
          "criteria": {
            "billing": "Payments, credits or invoices",
            "export": "Rendering or exporting files"
          },
          "instructions": "Which product area is affected?",
          "type": "choice"
        },
        "blocked": {
          "instructions": "Is the customer unable to complete their work without a workaround?",
          "type": "noul"
        },
        "impact": {
          "criteria": [
            "Cosmetic issue",
            "Work is slower, but a workaround exists",
            "Work cannot continue"
          ],
          "instructions": "How much does this issue affect the customer's work?",
          "type": "score"
        }
      }
    }
    

### Salida
    
    
    {
      "answers": {
        "area": {
          "choice": "export",
          "confidence": 0.86,
          "probabilities": {
            "billing": 0.07,
            "export": 0.93
          },
          "type": "choice"
        },
        "blocked": {
          "confidence": 0.94,
          "noul": 0.97,
          "type": "noul"
        }
      },
      "usage": {
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 182
          }
        ],
        "total_input_tokens": 182,
        "total_output_tokens": 0,
        "total_tokens": 182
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/gemini-decisions/gemini-decision-2/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/gemini-decisions/gemini-decision-2/code)

[AI Skin Enhancer Flexible](https://docs.comfy.org/es/development/comfy-router/models/freepik/ai-skin-enhancer-flexible/code)[Gemini Omni 1.1 Flash](https://docs.comfy.org/es/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code)
