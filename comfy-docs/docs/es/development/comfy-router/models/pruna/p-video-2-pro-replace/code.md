---
url: https://docs.comfy.org/es/development/comfy-router/models/pruna/p-video-2-pro-replace/code/
title: Usa P Video 2 Pro Replace con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:54.724797+00:00
---

# Usa P Video 2 Pro Replace con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/pruna/p-video-2-pro-replace/code/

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



Pruna

# Usa P Video 2 Pro Replace con Comfy Router

Copiar páginaCopiar página

Llama a pruna/p-video-2-pro-replace mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `pruna/p-video-2-pro-replace`, ofrecida por Comfy Router desde Pruna. **Entrada:** Video, Imagen, Texto · **Salida:** Video + Audio

Este modelo solo está disponible en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-replace/requests` y consulta el resultado periódicamente, como hacen los fragmentos de código de abajo. La ruta síncrona (`POST /v2/models/pruna/p-video-2-pro-replace`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `pruna/p-video-2-pro-replace` **Endpoint:** `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-replace/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "pruna/p-video-2-pro-replace",
                {
                    "input": {
                        "images": ["https://example.com/person.png"],
                        "resolution": "768p",
                        "video": "https://example.com/source.mp4",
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
    const handle = await comfy.models.submit("pruna/p-video-2-pro-replace", {
      input: {
        images: ["https://example.com/person.png"],
        resolution: "768p",
        video: "https://example.com/source.mp4",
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
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-replace/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"images\":[\"https://example.com/person.png\"],\"resolution\":\"768p\",\"video\":\"https://example.com/source.mp4\"}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2-pro-replace/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-replace/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

input

object

requerido

Parámetros de P-Video-2-Pro Replace. La tarea se factura por segundo del video devuelto, medido a partir del archivo devuelto y redondeado hacia abajo a un segundo entero, según la tarifa de `resolution`.

input.enable_copyright_filter

boolean

predeterminado:"false"

Rechaza una solicitud que muestre o pida un personaje protegido por derechos de autor, una marca registrada, un logotipo o la imagen de una persona real.

input.enable_safety_filter

boolean

predeterminado:"true"

Ejecuta el filtro de seguridad del proveedor en esta solicitud. Está activado salvo que se establezca en false. El proveedor siempre aplica algunas categorías.

input.ignore_audio

boolean

predeterminado:"false"

Genera sin el audio de origen, por lo que los labios no lo siguen. Con `save_audio`, la banda sonora se añade igualmente a la salida.

input.images

string[]

requerido

URI de las imágenes de las nuevas personas. Una imagen reemplaza a la persona principal. Dos imágenes reemplazan a dos personas, asignadas de izquierda a derecha salvo que `instruction_prompt` indique lo contrario. Las imágenes adicionales se ignoran.

input.instruction_prompt

string

predeterminado:"\"\""

Quién reemplaza a quién, u otras instrucciones de colocación.

input.resolution

string

predeterminado:"\"768p\""

Resolución de salida: 480p, 768p, 1080p, 2k o 4k. 1080p, 2k y 4k aplican upscale al video de 768p.

input.save_audio

boolean

predeterminado:"true"

Conserva la banda sonora de origen en la salida.

input.seed

integer

Semilla para generación reproducible.

input.video

string

requerido

URI del video de origen. MP4, MOV o WebM, de al menos 1 segundo, hasta 8K, con una relación de aspecto entre 1:4 y 4:1. Define el movimiento, la escena, el audio y la duración de la salida. Solo se usan los primeros 120 segundos.

Generado a partir del esquema que el Router sirve en `GET /v2/models/pruna/p-video-2-pro-replace/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

error

string

Mensaje de error. Presente cuando el estado es Fallido.

generation_url

string

URL del video finalizado. Presente cuando el estado es succeeded.

message

string

Mensaje de progreso legible para humanos.

moderation

object

Veredicto del verificador de seguridad de Pruna. Presente en un estado fallido cuando la moderación de contenido bloqueó la predicción.

moderation.blocked

boolean

Si el verificador de seguridad bloqueó la predicción.

moderation.can_disable

boolean

Indica si el bloqueo proviene de un filtro de seguridad que la solicitud podría desactivar.

moderation.categories

string[]

Categorías de la política de contenido que activaron el bloqueo, por ejemplo sexual.

moderation.message

string

Resumen legible del bloque.

moderation.phase

string

Qué se revisó: entrada (la solicitud enviada) o salida (el video generado).

moderation.reason

string

Motivo legible del bloqueo.

status

string

Estado de la predicción: Iniciando, Procesando, Completado, Fallido o Cancelada.

## Ejemplos

### Entrada
    
    
    {
      "input": {
        "images": [
          "https://example.com/person.png"
        ],
        "resolution": "768p",
        "video": "https://example.com/source.mp4"
      }
    }
    

### Salida
    
    
    {
      "generation_url": "https://example.invalid/pruna/p-video-2/output.mp4",
      "status": "succeeded"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 25 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/pruna/p-video-2-pro-replace/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/pruna/p-video-2-pro-replace/code)

[P Video 2 Pro Reference](https://docs.comfy.org/es/development/comfy-router/models/pruna/p-video-2-pro-reference/code)[P Video 2](https://docs.comfy.org/es/development/comfy-router/models/pruna/p-video-2/code)
