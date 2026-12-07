---
url: https://docs.comfy.org/es/development/comfy-router/models/viggle/remake/code/
title: Usa Remake con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:36.077863+00:00
---

# Usa Remake con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/viggle/remake/code/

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



Viggle

# Usa Remake con Comfy Router

Copiar páginaCopiar página

Llama a viggle/remake con Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `viggle/remake`, servido por Comfy Router desde Viggle. **Entrada:** Image, Video, Text · **Salida:** Video

Este modelo solo funciona en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/viggle/remake/requests` y consulta el resultado periódicamente, como hacen los fragmentos siguientes. La ruta síncrona (`POST /v2/models/viggle/remake`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recopilación de resultados.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP sin procesar. **ID del modelo:** `viggle/remake` **Endpoint:** `POST https://api.comfy.org/v2/models/viggle/remake/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "viggle/remake",
                {
                    "character_image_urls": ["https://example.invalid/viggle/character.png"],
                    "driving_video_url": "https://example.invalid/viggle/dance.mp4",
                    "enhance_mode": "planner",
                },
            )
            print("request_id:", handle.request_id)  # con el ID del modelo, todo lo que necesita otro proceso
    
            # Sondea hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("viggle/remake", {
      character_image_urls: ["https://example.invalid/viggle/character.png"],
      driving_video_url: "https://example.invalid/viggle/dance.mp4",
      enhance_mode: "planner",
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
    curl https://api.comfy.org/v2/models/viggle/remake/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"character_image_urls\": [\"https://example.invalid/viggle/character.png\"], \"driving_video_url\": \"https://example.invalid/viggle/dance.mp4\", \"enhance_mode\": \"planner\"}"
    
    # 2. Sondea hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo del estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

character_image_url

string

URL https pública de una imagen de personaje. Envía esta o `character_image_urls`, pero no ambas.

character_image_urls

string[]

URLs https públicas de hasta 10 imágenes de personaje, en orden (Character1, Character2 y así sucesivamente). Envía esta o `character_image_url`, pero no ambas.

driving_video_url

string

requerido

URL https pública del video conductor, de hasta 100 MiB: de 5 a 16 segundos para `normal` y `planner`, de 5 a 60 segundos para `agent`.

enhance_mode

string

predeterminado:"\"planner\""

Nivel de preparación. Define el precio por cada segundo iniciado del video conductor: `normal` 1 crédito Viggle, `planner` 5, `agent` 10.Valores posibles: `normal`, `planner`, `agent`

prompt

string

Etiquetas objetivo `<Character1>`, `<Character2>` en orden para `normal` y `planner`, o una instrucción de edición libre para `agent`.

watermark

boolean

Incrusta una marca de agua de Viggle. No cambia el precio.

Generados a partir del esquema que Router expone en `GET /v2/models/viggle/remake/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

alpha_url

string

El video de máscara alfa de un render con transparencia, una vez listo.

completed_at

string

created_at

string

credits_used

number

Créditos Viggle que se cobran a la tarea, definidos una vez que está lista.Formato: `double`

duration_seconds

number

Duración en segundos sobre la que se basa el cobro, definida una vez que la tarea está lista.Formato: `double`

error

object

Objeto de error de Viggle, definido cuando la tarea falló.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

estimated_wait_seconds

integer

Segundos aproximados que quedan de un Remake en cola o en ejecución. Null una vez que termina.

id

string

Id del render (prefijo `render_`) o id de Remake (prefijo `anim_`). Consúltalo en la ruta de videos.

progress

integer

Progreso de 0 a 100, cuando se conoce.

queue_position

integer

Número de tareas por delante de un Remake en cola. Null una vez que se ejecuta.

stage

string

Etapa general de progreso mientras el render se ejecuta.

status

string

Estado: en cola, en proceso, listo, fallido o cancelado.

video_url

string

El video finalizado, una vez listo. La URL dura una hora.

## Ejemplos

### Entrada
    
    
    {
      "character_image_urls": [
        "https://example.invalid/viggle/character.png"
      ],
      "driving_video_url": "https://example.invalid/viggle/dance.mp4",
      "enhance_mode": "planner"
    }
    

### Salida
    
    
    {
      "alpha_url": null,
      "credits_used": 5.04,
      "duration_seconds": 5.04,
      "error": null,
      "id": "render_job_38d67fcfb717e8d4",
      "progress": 100,
      "status": "ready",
      "video_url": "https://example.invalid/viggle/output.mp4"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/viggle/remake/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/viggle/remake/code)

[Motion Capture](https://docs.comfy.org/es/development/comfy-router/models/viggle/motion-capture/code)[Text To Motion](https://docs.comfy.org/es/development/comfy-router/models/viggle/text-to-motion/code)
