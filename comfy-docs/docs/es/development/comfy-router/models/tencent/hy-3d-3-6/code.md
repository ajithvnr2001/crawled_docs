---
url: https://docs.comfy.org/es/development/comfy-router/models/tencent/hy-3d-3-6/code/
title: Usa Hy 3D 3.6 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:35.194563+00:00
---

# Usa Hy 3D 3.6 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/tencent/hy-3d-3-6/code/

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



Tencent

# Usa Hy 3D 3.6 con Comfy Router

Copiar páginaCopiar página

Llama a tencent/hy-3d-3.6 mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve el Router.

Copiar páginaCopiar página

Referencia de API para `tencent/hy-3d-3.6`, servida por Comfy Router de Tencent. **Entrada:** Texto, Imagen · **Salida:** 3D

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP directo. **ID del modelo:** `tencent/hy-3d-3.6` **Endpoint:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6`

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
            "tencent/hy-3d-3.6",
            {
                "generate_type": "Geometry",
                "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) recorre el estado, la cancelación y la recogida.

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
                "tencent/hy-3d-3.6",
                {
                    "generate_type": "Geometry",
                    "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Sondea hasta que la solicitud se complete, esperando el Retry-After que indique el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga útil propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o fue cancelada genera aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Sondea hasta que la solicitud se complete, esperando el Retry-After que indique el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o fue cancelada se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Enviar. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    
    # 2. Sondear hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoger. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

ao_strength

number

Intensidad de oclusión ambiental, de 0 a 1. Solo para entrada multivista. Valor predeterminado 0.Alcance: `0` a `1`

bake_lighting

boolean

verdadero conserva la iluminación y las sombras de la imagen. falso las elimina. Solo Normal. Valor predeterminado falso.

enable_pbr

boolean

Devuelve resultados de textura PBR. Solo Normal. Valor predeterminado falso.

face_count

integer

Cantidad objetivo de caras. Valor predeterminado 2000000.Alcance: `1000` a `2000000`

face_strict_mode

boolean

verdadero fuerza la cantidad objetivo exacta de caras. De lo contrario, la cantidad se ajusta según el error geométrico.

generate_type

string

Normal (modelo con textura, predeterminado) o Geometry (solo geometría). Distingue mayúsculas y minúsculas.Valores posibles: `Normal`, `Geometry`

image_base64

string

Imagen de entrada codificada en Base64. Mismos formatos y dimensiones que image_url, hasta 6 MB.

image_url

string

URL de la imagen de entrada. JPG, PNG, JPEG o WebP, de 128 a 5000 px por lado, menos de 10 MB. Requerido como vista frontal junto con multi_view_images.

model

string

El modelo a ejecutar. En la ruta de Comfy Router lo proporciona la ruta (`/v2/models/tencent/{model}`) y puede omitirse o enviarse como null; Router escribe aquí el modelo de la ruta después de la validación.

multi_view_images

object[]

Vistas adicionales del sujeto, una imagen por vista. Necesita la vista frontal en image_url.

multi_view_images[].view_image_url

string

requerido

URL de la imagen para esta vista. JPG o PNG

multi_view_images[].view_type

string

requerido

La vista. Una de back, left, right, top, bottom, left_front, right_front. Cada vista como máximo una vez

prompt

string

prompt de texto a 3D, hasta 1024 caracteres UTF-8. No lo envíes junto con una imagen.

seam_less

boolean

verdadero produce menos costuras. falso conserva más detalle. Solo Normal. Valor predeterminado falso.

style

string

Solo para entrada de texto. Valor predeterminado ninguno.Valores posibles: `qinghuaci`, `china_style`, `sculpture`, `cartoon`, `cyberpunk`

tex_fmt

string

Formato de textura. Solo Normal. Valor predeterminado jpeg.Valores posibles: `png`, `jpeg`, `jpg`, `webp`

tex_res

string

Resolución de textura. Solo Normal. Valor predeterminado 4k.Valores posibles: `2k`, `4k`, `8k`

Generado a partir del esquema que Router sirve en `GET /v2/models/tencent/hy-3d-3.6/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

completed_at

integer

Marca de tiempo Unix en segundosFormato: `int64`

created_at

integer

Marca de tiempo Unix en segundosFormato: `int64`

data

object[]

Archivos de resultado de una tarea completada

data[].preview_image_url

string

URL de la vista previa de imagen

data[].type

string

Tipo de archivo, por ejemplo obj o glb

data[].url

string

URL del archivo, válida durante 24 horas

error

object

Detalles del error. Presente solo en una solicitud fallida

error.code

string

Código de error

error.message

string

Mensaje de error

error.request_id

string

Identificador único de la solicitud

error.type

string

Tipo de error

id

string

ID de la tarea

object

string

Tipo de objeto. El valor es 3d_job

request_id

string

Identificador único de la solicitud

status

string

Estado de la tarea. Uno de queued, in_progress, completed, failed

## Ejemplos

### Entrada
    
    
    {
      "generate_type": "Geometry",
      "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png"
    }
    

### Salida
    
    
    {
      "completed_at": 1784884900,
      "created_at": 1784884760,
      "data": [
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "obj",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.zip"
        },
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "glb",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.glb"
        }
      ],
      "id": "1472100320",
      "object": "3d_job",
      "request_id": "ab3beaeb-b4aa-4387-b5aa-e2ec1bba4ef0",
      "status": "completed"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/tencent/hy-3d-3-6/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/tencent/hy-3d-3-6/code)

[Hunyuan Image 3.5](https://docs.comfy.org/es/development/comfy-router/models/tencent/hunyuan-image-3-5/code)[P1 20260311 Image To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
