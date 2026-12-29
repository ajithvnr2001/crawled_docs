---
url: https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/flux-3-1-image/code/
title: Usa FLUX 3.1 Image con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:05.951580+00:00
---

# Usa FLUX 3.1 Image con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/flux-3-1-image/code/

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



Black Forest Labs

# Usa FLUX 3.1 Image con Comfy Router

Copiar páginaCopiar página

Llama a bfl/flux-3.1-image mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `bfl/flux-3.1-image`, ofrecida por Comfy Router desde Black Forest Labs. **Entrada:** Texto, Imagen · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `bfl/flux-3.1-image` **Endpoint:** `POST https://api.comfy.org/v2/models/bfl/flux-3.1-image`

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
            "bfl/flux-3.1-image",
            {
                "aspect_ratio": "16:9",
                "mode": "fast",
                "prompt": "A red fox in a snowy forest",
                "resolution": "1MP",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("bfl/flux-3.1-image", {
      aspect_ratio: "16:9",
      mode: "fast",
      prompt: "A red fox in a snowy forest",
      resolution: "1MP",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"mode\": \"fast\", \"prompt\": \"A red fox in a snowy forest\", \"resolution\": \"1MP\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "bfl/flux-3.1-image",
                {
                    "aspect_ratio": "16:9",
                    "mode": "fast",
                    "prompt": "A red fox in a snowy forest",
                    "resolution": "1MP",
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
    const handle = await comfy.models.submit("bfl/flux-3.1-image", {
      aspect_ratio: "16:9",
      mode: "fast",
      prompt: "A red fox in a snowy forest",
      resolution: "1MP",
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
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"mode\": \"fast\", \"prompt\": \"A red fox in a snowy forest\", \"resolution\": \"1MP\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

aspect_ratio

string

predeterminado:"\"auto\""

Relación de aspecto de salida: auto, match_first_image, 21:9, 2:1, 16:9, 3:2, 7:5, 4:3, 5:4, 1:1, 4:5, 3:4, 5:7, 2:3, 9:16, 1:2 o 9:21. auto elige una relación de aspecto a partir del prompt; match_first_image conserva el encuadre de la primera imagen.

bounding_boxes

object[]

Hasta 32 cajas que indican dónde va cada elemento. Cada caja es [arriba, izquierda, abajo, derecha] como fracciones de la imagen desde la esquina superior izquierda. Usa bbox para colocar un objeto en una imagen nueva, o src_bbox y tgt_bbox con from para mover un objeto en una edición.

bounding_boxes[].bbox

number[]

Dónde va un objeto nuevo en la salida, para una solicitud sin imágenes. Con imágenes, usa `from`, `src_bbox` y `tgt_bbox` en su lugar.

bounding_boxes[].desc

string

Descripción breve del objeto.

bounding_boxes[].from

string

De qué imagen proviene el objeto: ref_image_0 para la primera imagen en images, ref_image_1 para la segunda, y así sucesivamente, o target para un objeto nuevo.

bounding_boxes[].id

string

Nombre opcional para la caja.

bounding_boxes[].src_bbox

number[]

Dónde está ahora el objeto, en la imagen que indica `from`. Omítelo cuando `from` sea `target`: un objeto nuevo no tiene una posición actual.

bounding_boxes[].tgt_bbox

number[]

Dónde va el objeto en la salida.

grounding

string

predeterminado:"\"off\""

Permite que el modelo busque en la web imágenes de referencia y datos antes de generar: off nunca busca, auto decide en cada solicitud, force siempre busca.Posibles valores: `off`, `auto`, `force`

height

integer

Alto exacto de salida en píxeles. Configúralo junto con el ancho; el par sobrescribe aspect_ratio y resolución, hasta 16 MP y 8:1.Rango: `1` a `…`

images

string | string[]

De una a diez imágenes de referencia que el prompt edita o toma como base, cada una como URL http(s) o cadena base64, con un máximo de 20 MB cada una. Una sola cadena se trata como una lista de un elemento. Con una máscara, como máximo nueve.

mask

string

Una máscara en blanco y negro para una edición local de la primera imagen de Imágenes, como URL http(s) o cadena base64, con la relación de aspecto de la primera imagen. Las zonas blancas pueden cambiar; las negras se mantienen tal como están.

mode

string

predeterminado:"\"quality\""

fast cuesta menos y está diseñado para volumen; quality es mejor en tipografía, consistencia entre muchas referencias y detalle fino. Ambos modos aceptan los mismos campos.Posibles valores: `fast`, `quality`

output_format

string

predeterminado:"\"jpeg\""

Formato de la imagen de salida.Posibles valores: `jpeg`, `png`

prompt

string

requerido

Descripción en texto de la imagen que vas a generar, o de la edición que vas a aplicar a las imágenes de referencia.

resolution

string

Tamaño de salida: un recuento de megapíxeles (1MP, 2MP, 4MP, 8MP, 12MP, 16MP), un tamaño equivalente cuadrado (1k, 2k, 4k) o un tamaño de video (hd, fhd, qhd, uhd, que también fija la relación de aspecto). El precio va en función del tamaño de salida. Requerido a menos que definas ancho y alto. La API rechaza auto y match_first_image con un 400 por ahora, porque BFL los cobra al precio de 16MP cuando se envía la tarea.

safety_tolerance

integer

predeterminado:"2"

Nivel de tolerancia para la moderación de entrada y salida, donde 0 es el más estricto. BFL documenta un máximo de 4, salvo que haya aprobado un nivel superior para la organización.Rango: `0` a `…`

user

string

Identificador opcional del usuario final, para una plataforma que atiende a sus propios usuarios.

version

string

predeterminado:"\"latest\""

Versión del endpoint. latest es la única opción durante el acceso anticipado.

width

integer

Ancho de salida exacto en píxeles. Configúralo junto con el alto; el par anula aspect_ratio y resolution, hasta 16 MP y 8:1.Rango: `1` a `…`

Generado a partir del esquema que el Router sirve en `GET /v2/models/bfl/flux-3.1-image/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

cost

number

Costo en créditos reportado por el proveedor, que se completa cuando la tarea pasa a Listo.Formato: `float`

id

string

requerido

Identificador de tarea de BFL.

progress

number

Progreso de generación opcional reportado por BFL.Rango: `0` a `1`Formato: `float`

result

object

requerido

La generación finalizada. Aquí no puede ser nula: la entrada `required` de este componente es una promesa de que un `200` lleva el resultado, y un `result` anulable la reduciría a una simple comprobación de presencia de la clave.

result.cost

number

Costo de la generación reportado por el proveedor. Este es el número de BFL, no el cargo de Comfy.Formato: `double`

result.duration

number

Duración de generación reportada por el proveedor, en segundos.Formato: `double`

result.end_time

number

Hora de finalización de la generación reportada por el proveedor, en segundos desde la época Unix. `double` por la misma razón que `start_time`.Formato: `double`

result.prompt

string

El prompt con el que realmente se ejecutó la generación, después de cualquier ampliación del prompt (upsampling).

result.sample

string (uri)

URL firmada para el recurso generado. Router vuelve a alojar el recurso en el almacenamiento de Comfy y reescribe este campo, así que normalmente es una URL alojada por Comfy válida por hasta 24 horas: se firma por 24 horas al generarse y se recupera de una caché de 23 horas, por lo que una consulta posterior puede devolver una con tan solo una hora restante; un nodo hoja cuyo realojamiento no se pudo realizar conserva en su lugar la URL de entrega de corta duración propia de BFL: aproximadamente dos horas para video y aproximadamente diez minutos para imágenes. En cualquier caso, el enlace expira, así que descarga el recurso en lugar de guardar la URL.Formato: `uri`

result.seed

integer

La semilla que utilizó la generación, ya sea suministrada o elegida por el proveedor. Se declara como `int64` porque BFL devuelve semillas superiores a 2^31 (por ejemplo, 2784347701), que un `integer` sin formato genera como un campo de 32 bits en muchos generadores de SDK.Formato: `int64`

result.start_time

number

Hora de inicio de la generación reportada por el proveedor, en segundos desde la época Unix. `double`, no `float`: el espaciado de float32 cerca de un valor de época actual es de ~128 segundos, lo que colapsa todo el lapso de una generación a un único valor decodificado.Formato: `double`

status

string

requerido

Estado de la tarea: Pendiente, Razonando, Generando, Listo, Solicitud moderada, Contenido moderado, Error o Tarea no encontrada.

## Ejemplos

### Entrada
    
    
    {
      "aspect_ratio": "16:9",
      "mode": "fast",
      "prompt": "A red fox in a snowy forest",
      "resolution": "1MP"
    }
    

### Salida
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 29 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/black-forest-labs/flux-3-1-image/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)

[FLUX 2 Pro](https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/flux-2-pro/code)[FLUX 3.1 Video](https://docs.comfy.org/es/development/comfy-router/models/black-forest-labs/flux-3-1-video/code)
