---
url: https://docs.comfy.org/es/development/comfy-router/models/fal/recast-pro/code/
title: Usa Recast Pro con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:32.887246+00:00
---

# Usa Recast Pro con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/fal/recast-pro/code/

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



fal

# Usa Recast Pro con Comfy Router

Copiar páginaCopiar página

Llama a fal/recast-pro mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `fal/recast-pro`, ofrecido por Comfy Router desde fal. **Entrada:** Video, Imagen, Texto · **Salida:** Video + Audio

Este modelo solo está disponible en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` y consulta el resultado periódicamente, como hacen los fragmentos de código a continuación. La ruta síncrona (`POST /v2/models/fal/recast-pro`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `fal/recast-pro` **Endpoint:** `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y puedes recoger el resultado cuando esté listo, desde este proceso o desde otro.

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
                "fal/recast-pro",
                {
                    "prompt": "Replace the person with @Image1.",
                    "reference_image_urls": ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
                    "resolution": "480p",
                    "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, todo lo que otro proceso necesita
    
            # Consulta hasta que se complete la solicitud, esperando el Retry-After que indica el servidor.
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
    const handle = await comfy.models.submit("fal/recast-pro", {
      prompt: "Replace the person with @Image1.",
      reference_image_urls: ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
      resolution: "480p",
      video_url: "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, todo lo que otro proceso necesita
    
    // Consulta hasta que se complete la solicitud, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló genera un rechazo aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Replace the person with @Image1.\", \"reference_image_urls\": [\"https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg\"], \"resolution\": \"480p\", \"video_url\": \"https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

enable_safety_checker

boolean

predeterminado:"true"

Activa o desactiva el verificador de seguridad de fal.

keep_original_outfit

boolean

predeterminado:"false"

Activado: las nuevas personas siempre llevan la ropa de las personas a las que reemplazan, y solo el rostro y el cabello provienen de las fotos. Desactivado: el prompt decide.

prompt

string

Opcional. Quién se convierte en quién y qué ropa lleva, por ejemplo, “Replace the dog with @Image1.” Un prompt que nombra una foto debe nombrarlas todas. Sin un prompt, todas las fotos muestran a la misma nueva persona o animal, que reemplaza al principal del video.

reference_image_urls

string[]

requerido

URLs de una a 10 fotos de la nueva persona o animal, o de los dos nuevos. El prompt las nombra @Image1, @Image2 y así sucesivamente, en este orden.

resolution

string

predeterminado:"\"720p\""

Resolución de salida: 480p, 720p o 1080p. El precio por segundo de salida se duplica cada vez que sube un nivel.

video_url

string

requerido

URL del video fuente (MP4, MOV, WebM, M4V o GIF). fal acepta un video de 5 a 45 segundos. La salida dura lo mismo que el video fuente y fal cobra por segundo de salida.

Generado a partir del esquema que Router sirve en `GET /v2/models/fal/recast-pro/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

video

object

requerido

El archivo de video recast, con el sonido del video fuente.

video.content_type

string

Tipo MIME del archivo de video.

video.file_name

string

Nombre del archivo de video.

video.file_size

integer

Tamaño del archivo de video en bytes.

video.url

string

requerido

URL del video recast.

## Ejemplos

### Entrada
    
    
    {
      "prompt": "Replace the person with @Image1.",
      "reference_image_urls": [
        "https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"
      ],
      "resolution": "480p",
      "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4"
    }
    

### Salida
    
    
    {
      "video": {
        "content_type": "video/mp4",
        "file_name": "recast.mp4",
        "file_size": 2206219,
        "url": "https://example.invalid/fal/recast-pro/recast.mp4"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/fal/recast-pro/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/fal/recast-pro/code)

[Patina](https://docs.comfy.org/es/development/comfy-router/models/fal/patina/code)[S2.1 Pro](https://docs.comfy.org/es/development/comfy-router/models/fishaudio/s2-1-pro/code)
