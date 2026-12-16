---
url: https://docs.comfy.org/es/development/comfy-router/models/hi3d/hi3dv3-0/code/
title: Usa Hi3dv3.0 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:33.238382+00:00
---

# Usa Hi3dv3.0 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/hi3d/hi3dv3-0/code/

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

# Usa Hi3dv3.0 con Comfy Router

Copiar páginaCopiar página

Llama a hi3d/hi3dv3.0 a través de Comfy Router: endpoint, forma de la petición y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `hi3d/hi3dv3.0`, servida por Comfy Router de Hi3d. **Entrada:** Imagen, 3D · **Salida:** 3D

Este modelo es solo en cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/hi3d/hi3dv3.0/requests` y consulta el resultado periódicamente, como hacen los fragmentos de código a continuación. La ruta síncrona (`POST /v2/models/hi3d/hi3dv3.0`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recopilación.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada sobre HTTP sin procesar. **ID del modelo:** `hi3d/hi3dv3.0` **Endpoint:** `POST https://api.comfy.org/v2/models/hi3d/hi3dv3.0/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro.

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
                "hi3d/hi3dv3.0",
                {
                    "format": "2",
                    "images": "https://example.invalid/hi3d/chair.png",
                    "request_type": "3",
                    "resolution": "2048quality",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que otro proceso necesita
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # El payload propio del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud fallida o cancelada lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("hi3d/hi3dv3.0", {
      format: "2",
      images: "https://example.invalid/hi3d/chair.png",
      request_type: "3",
      resolution: "2048quality",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que otro proceso necesita
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud fallida o cancelada se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/hi3d/hi3dv3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"format\": \"2\", \"images\": \"https://example.invalid/hi3d/chair.png\", \"request_type\": \"3\", \"resolution\": \"2048quality\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/hi3d/hi3dv3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/hi3d/hi3dv3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

face

integer

Número de caras del modelo de salida.

format

string

Formato de salida. 1 obj (predeterminado), 2 glb, 3 stl, 4 fbx, 5 usdz, 6 3mf.Valores posibles: `1`, `2`, `3`, `4`, `5`, `6`

images

string

Una imagen, ya sea como una URL https que Router obtiene en nombre de quien llama o como un URI `data:image/<format>;base64,<payload>` que lleva los bytes de forma inline. Los tipos de imagen aceptados son png, webp y jpeg, y ese conjunto SE APLICA en el momento de la resolución en lugar de dejarse en manos del proveedor: un svg, gif, avif o tiff se rechaza aquí, nombrando la imagen que enviaste, en lugar de convertirse en un error del socio a dos saltos de la causa. Prefiere la forma de URL. Un payload base64 se infla aproximadamente 4/3 y todo el cuerpo de la solicitud tiene un límite de 100 MiB, así que la forma inline llega a su límite cerca de una imagen fuente de 75 MB; una URL evita eso por completo. Los límites de medios por imagen y por solicitud indicados al final de esta descripción son más estrictos que el límite del cuerpo, así que, para una imagen de cualquier tamaño real, son lo que encuentras primero. LA URL DEBE RESOLVERSE SIN TUS CREDENCIALES. Router la obtiene del lado del servidor y no envía ninguna credencial de quien llama con la solicitud, así que una URL prefirmada, es decir, una cuya firma está en la cadena de consulta, es la forma admitida. Un endpoint autenticado como `/api/assets/{id}/content` le responde a Router con 401 en lugar de la imagen; solicita esa URL tú mismo y pasa la URL firmada a la que redirige. LA OBTENCIÓN ESTÁ LIMITADA A UN CONJUNTO NOMBRADO DE HOSTS en lugar de a internet abierta, y la misma lista se vuelve a aplicar a cada salto de redirección, así como a la URL que envías; por lo tanto, una URL en cualquier otro host, o una que redirija fuera de la lista, se rechaza antes de contactar a cualquier proveedor. Hoy esa lista es únicamente la entrega de recursos propia de Comfy: una URL firmada de `storage.googleapis.com` dentro de un bucket de recursos de Comfy, que es la forma a la que te redirige `/api/assets/{id}/content`. Un CDN de un socio o un host https simple NO está en la lista. HAY DOS AMPLIACIONES EN DESPLIEGUE Y AMBAS ESTÁN DESACTIVADAS DE FORMA PREDETERMINADA HOY. Se lanzan detrás de UN interruptor y se habilitan juntas, así que trata todo lo que sigue como algo próximo, no como algo sobre lo que construir todavía; pregunta antes de confiar en cualquiera de las dos. LA PRIMERA es el bucket en el que `POST /customers/storage` firma tu subida. Hasta que el despliegue llegue a tu entorno, una URL de carga de ese endpoint se rechaza aquí, aunque el bucket es de Comfy y el host es el mismo; por lo tanto, “subir a Comfy y luego pasar la URL” NO funciona todavía, y la forma que sí funciona es la URL firmada a la que redirige `/api/assets/{id}/content`. LA SEGUNDA SE HABILITA POR CUENTA en lugar de para todos a la vez, porque el bucket detrás de estos hosts es tuyo, no nuestro: incluso cuando el interruptor anterior esté activado, una cuenta que no tenga habilitados los medios entrantes de terceros recibe un rechazo, y se le indica así con esas palabras, en lugar de decirle que el host no es compatible. Pide a tu contacto de Comfy que la habilite para tu cuenta. Además, admite estos hosts de almacenamiento de objetos de terceros, donde el bucket es tuyo y Router no reclama propiedad sobre él: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` y `s3.<region>.amazonaws.com`, ya sea en la forma de estilo de ruta o con el prefijo `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) y Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, incluido el endpoint `oss-accelerate`). Esos son endpoints de almacenamiento de objetos específicamente: un endpoint de propósito general en el mismo dominio del proveedor, como un disparador de Alibaba Function Compute, no está en la lista y se rechaza. LO QUE SE COMPARA ES LA FORMA DEL NOMBRE DE HOST, NO EL PROVEEDOR; por lo tanto, nombrar un proveedor arriba NO significa que se acepte toda URL que ese proveedor pueda emitir, y vale la pena señalar directamente tres casos cercanos pero incorrectos porque quien llama puede llegar razonablemente con cada uno de ellos. Un DOMINIO PERSONALIZADO de R2 (`cdn.example.com`) NO se acepta: Cloudflare documenta `pub-<hash>.r2.dev` como un nombre de host de depuración con límite de velocidad y dirige el tráfico de producción a un dominio personalizado, pero un dominio personalizado no lleva nada en su nombre de host que lo identifique como R2, así que Router no puede distinguirlo de cualquier otro host y lo rechaza; firma previamente el endpoint `<account>.r2.cloudflarestorage.com`, o usa la forma `pub-<hash>.r2.dev`. El endpoint dualstack IPv6 de S3 (`s3.dualstack.<region>.amazonaws.com`) tampoco se acepta; usa el endpoint regional simple. Tampoco se acepta la zona DNS alternativa de Azure Blob (`<account>.z<N>.blob.storage.azure.net`); usa `<account>.blob.core.windows.net`. El rechazo que recibes nombra estas mismas formas, así que no tienes que venir aquí a leerlas. Los marcadores `<account>` y `pub-<hash>` de arriba muestran la forma con la que normalmente llegarás; no son una restricción de profundidad. La comparación se hace en el sufijo de dominio de almacenamiento de objetos, así que también se acepta un nombre más profundo dentro del mismo espacio de nombres (`a.b.pub-<hash>.r2.dev`). Lo que NO se amplía con eso es el propio espacio de nombres; el sufijo todavía tiene que ser uno de los enumerados. El ejemplo de abajo muestra solo la forma: un valor real también lleva los parámetros de consulta de firma, que se omiten deliberadamente aquí porque un ejemplo publicado vive para siempre en la especificación y una firma real es tanto una credencial filtrada como un enlace que deja de funcionar. Cada imagen tiene un límite de 25 MiB y las imágenes de una solicitud, de 64 MiB en total. Hay dos excepciones. En ideogram/ideogram-4-5 Precise Edit (una llamada que envía `image`) donde `context_window` está disponible, cada imagen puede medir hasta 50 MB (50,000,000 bytes) y 67,108,864 píxeles, y las imágenes de una solicitud, hasta 128 MiB en total. En una edición de gpt-image de OpenAI, cada imagen, máscara o marcado puede medir hasta 50 MB (50,000,000 bytes), y las imágenes de una solicitud, hasta 170 MiB en total; ese total depende del presupuesto de memoria del despliegue, y el rechazo nombra el límite que se aplicó.

mesh_url

string

URL http(s) pública del GLB que quieres texturizar. Solo con request_type 2.

multi_images

string[]

Hasta cuatro vistas, en orden frente, atrás, izquierda, derecha. Ajusta multi_images_bit para que coincida.

multi_images_bit

string

Cuatro caracteres 0 o 1 que marcan qué vistas contiene multi_images, en orden frente, atrás, izquierda, derecha.

pbr

string

predeterminado:"\"1\""

1 añade mapas PBR por 5 créditos adicionales, 0 los omite. Solo con request_type 2 y 3. Valor predeterminado: 1.Valores posibles: `0`, `1`

request_type

string

requerido

1 geometría, 2 texturiza el GLB de mesh_url, 3 geometría y textura.Valores posibles: `1`, `2`, `3`

resolution

string

predeterminado:"\"2048quality\""

Nivel de calidad, que fija el precio de request_type 1 y 3. Valor predeterminado: 2048quality.Valores posibles: `2048flash`, `2048quality`, `2048master`

rmbg

string

1 elimina el fondo de entrada, 0 lo conserva. Valor predeterminado: 1.Valores posibles: `0`, `1`

shading

number

Intensidad de eliminación de iluminación de 0.0 a 1.0.Alcance: `0` a `1`

Generado a partir del esquema que Router expone en `GET /v2/models/hi3d/hi3dv3.0/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

code

integer

Código de resultado de Hi3D. 200 indica éxito.

data

object

data.cover_url

string

URL de la vista previa de la imagen. Válida durante una hora.

data.credits_consumed

number

Créditos de Hi3D utilizados por la tarea.Formato: `double`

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

URL del archivo de resultado. Válida durante una hora.

msg

string

## Ejemplos

### Entrada
    
    
    {
      "format": "2",
      "images": "https://example.invalid/hi3d/chair.png",
      "request_type": "3",
      "resolution": "2048quality"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/hi3d/hi3dv3-0/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/hi3d/hi3dv3-0/code)

[Embroidery](https://docs.comfy.org/es/development/comfy-router/models/hi3d/embroidery/code)[Multicolor](https://docs.comfy.org/es/development/comfy-router/models/hi3d/multicolor/code)
