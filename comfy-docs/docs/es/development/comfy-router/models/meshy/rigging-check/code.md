---
url: https://docs.comfy.org/es/development/comfy-router/models/meshy/rigging-check/code/
title: Usa Rigging Check con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:22.924103+00:00
---

# Usa Rigging Check con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/meshy/rigging-check/code/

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



Meshy

# Usa Rigging Check con Comfy Router

Copiar páginaCopiar página

Llama a meshy/rigging-check mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `meshy/rigging-check`, servido por Comfy Router desde Meshy. **Entrada:** 3D · **Salida:** Texto

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP sin procesar. **ID del modelo:** `meshy/rigging-check` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/rigging-check`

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
            "meshy/rigging-check",
            {
                "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("meshy/rigging-check", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/rigging-check \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/meshy/rigging-check/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/development/comfy-router/queue) recorre el estado, la cancelación y la recogida.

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
                "meshy/rigging-check",
                {
                    "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                },
            )
            print("request_id:", handle.request_id)  # con el ID del modelo, todo lo que necesita otro proceso
    
            # Sondea hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # El payload propio del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("meshy/rigging-check", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
    });
    console.log("requestId:", handle.requestId); // con el ID del modelo, todo lo que necesita otro proceso
    
    // Sondea hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/meshy/rigging-check/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\"}"
    
    # 2. Sondea hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/rigging-check/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/meshy/rigging-check/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

input_task_id

string

requerido

El ID de una tarea de Meshy completada con éxito que tiene una vista previa de imagen, como una tarea de Text to 3D, Image to 3D, Remesh o Retexture.

Generado a partir del esquema que Router sirve en `GET /v2/models/meshy/rigging-check/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

consumed_credits

integer

Créditos de Meshy que consumió la tarea. 1 para una verificación, 0 para una tarea fallida. Nulo si Meshy aún no pudo leer el cargo.

created_at

integer

Marca de tiempo de cuándo se creó la tarea, en milisegundos.Formato: `int64`

expires_at

integer

Marca de tiempo de cuándo expira el resultado de la tarea, en milisegundos. Nulo si no ha finalizado.Formato: `int64`

finished_at

integer

Marca de tiempo de cuándo finalizó la tarea, en milisegundos. Nulo si no ha finalizado.Formato: `int64`

id

string

requerido

Identificador único de la tarea.

input

object

La entrada de la tarea, tal como Meshy la devuelve.

output

object

La respuesta de Rigging Check. Nulo hasta que la tarea se complete con éxito. No tiene URL de archivos.

output.animatable

boolean

verdadero si la API de Animation puede animar el modelo con rig. Nunca es verdadero cuando riggable es falso.

output.animation_type

string

El tipo de cuerpo con el que se hará el rig y se animará, como biped, quadruped u other.

output.reasons

object[]

Por qué no se puede hacer rig ni animar el modelo, y cómo solucionarlo. Vacío cuando riggable y animatable son ambos verdaderos.

output.reasons[].code

string

El código de la razón, como not_a_character, unsupported_body_type, multiple_subjects, has_base, not_standing, limbs_not_separated, facing_away o too_many_faces. Meshy puede agregar códigos.

output.reasons[].message

string

La razón y cómo solucionarla.

output.riggable

boolean

verdadero si se le puede hacer rig al modelo.

preceding_tasks

integer

La cantidad de tareas previas. Solo es significativo cuando status es PENDING.

progress

integer

Progreso de la tarea. 0 si no ha comenzado, 100 cuando se completa con éxito.

started_at

integer

Marca de tiempo de cuándo se inició la tarea, en milisegundos. Nulo si no ha comenzado.Formato: `int64`

status

string

requerido

Valores posibles: `SUCCEEDED`

task_error

object

La razón por la que falló una tarea. Nulo a menos que status sea FAILED.

task_error.code

string

El código de error.

task_error.doc_url

string

Un enlace a la documentación del error.

task_error.message

string

Mensaje de error detallado.

task_error.type

string

El tipo de error.

type

string

El tipo de la tarea, rig-check.

## Ejemplos

### Entrada
    
    
    {
      "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07"
    }
    

### Salida
    
    
    {
      "consumed_credits": 1,
      "created_at": 1796421600000,
      "expires_at": 1796680811000,
      "finished_at": 1796421611000,
      "id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e08",
      "output": {
        "animatable": true,
        "animation_type": "biped",
        "reasons": [],
        "riggable": true
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421602000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "rig-check"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/meshy/rigging-check/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/meshy/rigging-check/code)

[Remesh](https://docs.comfy.org/es/development/comfy-router/models/meshy/remesh/code)[Rigging](https://docs.comfy.org/es/development/comfy-router/models/meshy/rigging/code)
