---
url: https://docs.comfy.org/es/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code/
title: Usa Hy 3D Polygen Mesh 3.0 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:51.626195+00:00
---

# Usa Hy 3D Polygen Mesh 3.0 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code/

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

# Usa Hy 3D Polygen Mesh 3.0 con Comfy Router

Copiar páginaCopiar página

Llama a tencent/hy-3d-polygen-mesh-3.0 mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `tencent/hy-3d-polygen-mesh-3.0`, ofrecida por Comfy Router desde Tencent. **Entrada:** 3D · **Salida:** 3D

Este modelo solo está disponible en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests` y consulta el resultado periódicamente, como hacen los fragmentos de código de abajo. La ruta síncrona (`POST /v2/models/tencent/hy-3d-polygen-mesh-3.0`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `tencent/hy-3d-polygen-mesh-3.0` **Endpoint:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "tencent/hy-3d-polygen-mesh-3.0",
                {
                    "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
                    "num_of_faces": 20000,
                    "polygon_type": "triangle",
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
    const handle = await comfy.models.submit("tencent/hy-3d-polygen-mesh-3.0", {
      glb_url: "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
      num_of_faces: 20000,
      polygon_type: "triangle",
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
    curl https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"glb_url\": \"https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb\", \"num_of_faces\": 20000, \"polygon_type\": \"triangle\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

ascii_fbx_url

string

URL del modelo de entrada en formato FBX ASCII. Hasta 150 MB y 2000000 caras.

disable_normalization

boolean

Con true se desactiva la normalización del modelo de salida. Valor predeterminado: false.

fbx_url

string

URL del modelo de entrada en formato FBX binario. Hasta 150 MB y 2000000 caras.

glb_url

string

URL del modelo de entrada en formato GLB. Hasta 150 MB y 2000000 caras.

model

string

El modelo que se ejecutará. En la ruta de Comfy Router, este valor lo proporciona la ruta (`/v2/models/tencent/{model}`) y puedes omitirlo o enviarlo como null; Router escribe aquí el modelo de la ruta después de la validación.

num_of_faces

integer

Cantidad de caras objetivo, de 100 a 60000. Valor predeterminado: 20000. Con 0 se usa el valor predeterminado.Rango: `0` a `60000`

obj_url

string

URL del modelo de entrada en formato OBJ. Hasta 150 MB y 2000000 caras.

polygon_type

string

Tipo de cara del modelo de salida. Valor predeterminado: triangle.Posibles valores: `triangle`, `quadrilateral`

Generado a partir del esquema que el Router sirve en `GET /v2/models/tencent/hy-3d-polygen-mesh-3.0/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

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

data[].fbx_url

string

Solo para hy-3d-polygen-mesh-3.0. URL del archivo FBX, válida durante 24 horas

data[].glb_url

string

Solo para hy-3d-polygen-mesh-3.0. URL del archivo GLB, válida durante 24 horas

data[].image_url

string

Solo para hy-3d-polygen-mesh-3.0. URL de una imagen renderizada del modelo de salida

data[].obj_url

string

Solo para hy-3d-polygen-mesh-3.0. URL del archivo OBJ, válida durante 24 horas

data[].preview_image_url

string

URL de la vista previa de imagen

data[].quads_info

string

Solo para hy-3d-polygen-mesh-3.0. Datos de las caras cuadriláteras, cuando polygon_type es quadrilateral

data[].type

string

Tipo de archivo, por ejemplo obj o glb

data[].url

string

URL del archivo, válida durante 24 horas

error

object

Detalles del error. Presentes solo en una solicitud fallida

error.code

string

Código de error

error.message

string

Mensaje de error

error.request_id

string

Identificador único de solicitud

error.type

string

Tipo de error

id

string

ID de tarea

object

string

Tipo de objeto. El valor es 3d_job

request_id

string

Identificador único de solicitud

status

string

Estado de la tarea. Puede ser queued, in_progress, completed o failed

## Ejemplos

### Entrada
    
    
    {
      "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
      "num_of_faces": 20000,
      "polygon_type": "triangle"
    }
    

### Salida
    
    
    {
      "completed_at": 1784884900,
      "created_at": 1784884760,
      "data": [
        {
          "fbx_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.fbx",
          "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.glb",
          "image_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/render.png",
          "obj_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.obj"
        }
      ],
      "id": "1472100321",
      "object": "3d_job",
      "request_id": "0d5a2f0c-7b1e-4c0a-9a53-3f1c1f0a7d11",
      "status": "completed"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code)

[Hy 3D 3.6](https://docs.comfy.org/es/development/comfy-router/models/tencent/hy-3d-3-6/code)[P1 20260311 Image To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
