---
url: https://docs.comfy.org/es/development/comfy-router/models/hi3d/split/code/
title: Usar Split con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:33.838260+00:00
---

# Usar Split con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/hi3d/split/code/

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



Hi3d

# Usar Split con Comfy Router

Copiar páginaCopiar página

Llama a hi3d/split mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de la API para `hi3d/split`, que Comfy Router ofrece desde Hi3d. **Entrada:** 3D · **Salida:** 3D

Este modelo solo funciona en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/hi3d/split/requests` y consulta el resultado, como lo hacen los fragmentos de código a continuación. La ruta síncrona (`POST /v2/models/hi3d/split`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la obtención del resultado.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `hi3d/split` **Endpoint:** `POST https://api.comfy.org/v2/models/hi3d/split/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución; el resultado se recoge cuando está listo, ya sea desde este proceso o desde otro.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Lee COMFY_API_KEY del entorno.
    # Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "hi3d/split",
                {
                    "format": "2",
                    "mesh_url": "https://example.invalid/hi3d/figure.glb",
                    "model": "character",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # El payload propio del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    const handle = await comfy.models.submit("hi3d/split", {
      format: "2",
      mesh_url: "https://example.invalid/hi3d/figure.glb",
      model: "character",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Enviar. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/hi3d/split/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"format\": \"2\", \"mesh_url\": \"https://example.invalid/hi3d/figure.glb\", \"model\": \"character\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/hi3d/split/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoger. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/hi3d/split/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

format

string

Formato de salida. 1 obj (predeterminado), 2 glb, 3 stl, 4 fbx, 5 usdz, 6 3mf.Valores posibles: `1`, `2`, `3`, `4`, `5`, `6`

joint

string

Tipo de articulación de una división de personaje.

level

string

Nivel de división de una división general.Valores posibles: `low`, `medium`, `high`

merge

string

yes fusiona las articulaciones, no las mantiene separadas.Valores posibles: `yes`, `no`

mesh_url

string

requerido

URL http(s) pública del modelo que se va a dividir (GLB, STL u OBJ).

model

string

predeterminado:"\"character\""

Modelo de división. Ambos cobran lo mismo. De forma predeterminada es character.Valores posibles: `character`, `general`

part

string

Disposición de las partes de una división de personaje.

Generado a partir del esquema que Router sirve en `GET /v2/models/hi3d/split/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

code

integer

Código de resultado de Hi3D. 200 es éxito.

data

object

data.cover_url

string

URL de la vista previa de imagen. Válida por una hora.

data.credits_consumed

number

Créditos de Hi3D que usó la tarea.Formato: `double`

data.id

string

ID del resultado.

data.state

string

created, queueing, processing, success o failed.

data.task_id

string

data.url

string

URL del archivo de resultado. Válida por una hora.

msg

string

## Ejemplos

### Entrada
    
    
    {
      "format": "2",
      "mesh_url": "https://example.invalid/hi3d/figure.glb",
      "model": "character"
    }
    

### Salida
    
    
    {
      "code": 200,
      "data": {
        "cover_url": "https://example.invalid/hi3d/cover.png",
        "id": "1001",
        "state": "success",
        "task_id": "8f2c1d0e-4b6a-4c55-9a77-1f0e2d3c4b5a",
        "url": "https://example.invalid/hi3d/output.glb"
      },
      "msg": "success"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/hi3d/split/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/hi3d/split/code)

[Relief](https://docs.comfy.org/es/development/comfy-router/models/hi3d/relief/code)[Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/es/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)
