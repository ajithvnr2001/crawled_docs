---
url: https://docs.comfy.org/es/development/comfy-router/models/ideogram/ideogram-4-5/code/
title: Usa Ideogram 4.5 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:52:10.181973+00:00
---

# Usa Ideogram 4.5 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/ideogram/ideogram-4-5/code/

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



Ideogram

# Usa Ideogram 4.5 con Comfy Router

Copiar páginaCopiar página

Llama a ideogram/ideogram-4-5 mediante Comfy Router: endpoint, forma de la solicitud y la respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `ideogram/ideogram-4-5`, ofrecida por Comfy Router desde Ideogram. **Entrada:** Texto, Imagen · **Salida:** Imagen

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP sin procesar. **ID del modelo:** `ideogram/ideogram-4-5` **Endpoint:** `POST https://api.comfy.org/v2/models/ideogram/ideogram-4-5`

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
            "ideogram/ideogram-4-5",
            {
                "prompt": "A poster for a jazz festival, bold typography, warm colours",
                "quality": "low",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("ideogram/ideogram-4-5", {
      prompt: "A poster for a jazz festival, bold typography, warm colours",
      quality: "low",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A poster for a jazz festival, bold typography, warm colours\", \"quality\": \"low\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la recolección del resultado.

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
                "ideogram/ideogram-4-5",
                {
                    "prompt": "A poster for a jazz festival, bold typography, warm colours",
                    "quality": "low",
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
    const handle = await comfy.models.submit("ideogram/ideogram-4-5", {
      prompt: "A poster for a jazz festival, bold typography, warm colours",
      quality: "low",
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
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A poster for a jazz festival, bold typography, warm colours\", \"quality\": \"low\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

context_window

string

Solo Precise Edit; requiere `image`. La región de la imagen fuente sobre la que trabaja la edición, para que puedas editar una imagen muy grande en una sola zona y devolverla a tamaño completo con el resto intacto. `none` (el valor predeterminado) edita toda la imagen. `auto` ajusta una región alrededor de `mask` y requiere una. En caso contrario, envía `y_min,x_min,y_max,x_max` como cuatro bordes de píxel enteros no negativos, con `y_max` mayor que `y_min` y `x_max` mayor que `x_min`, al menos 256 píxeles por lado, una relación de aspecto entre 1:6 y 6:1, y como máximo 4,194,304 píxeles de área. Un valor distinto de `none` en una solicitud sin `image` se rechaza. `context_window` solo se acepta donde está habilitada la compuerta de ventana de contexto; donde no lo está, cualquier valor distinto de `none` se rechaza con 422.

enable_copyright_detection

boolean

Activa la detección de derechos de autor posterior a la generación.

image

string

Una imagen, ya sea como una URL https que Router obtiene en nombre de quien llama o como un URI `data:image/<format>;base64,<payload>` que lleva los bytes en línea. Los tipos de imagen aceptados son png, webp y jpeg, y ese conjunto se APLICA en el momento de la resolución en lugar de dejarlo al proveedor: un svg, gif, avif o tiff se rechaza aquí, nombrando la imagen que enviaste, en lugar de convertirse en un error de socio a dos saltos de la causa.Prefiere la forma de URL. Un payload base64 se infla aproximadamente 4/3 y todo el cuerpo de la solicitud está limitado a 100 MiB, así que la forma en línea llega como máximo a una imagen de origen de unos 75 MB; una URL evita eso por completo. Los límites de medios por imagen y por solicitud indicados al final de esta descripción son más estrictos que el límite del cuerpo, así que, para una imagen de cualquier tamaño real, son lo primero que encontrarás.LA URL DEBE RESOLVERSE SIN TUS CREDENCIALES. Router la obtiene del lado del servidor y no envía ninguna credencial de quien llama con la solicitud, así que una URL prefirmada, una cuya firma está en la cadena de consulta, es la forma admitida. Un endpoint autenticado como `/api/assets/{id}/content` responde a Router con 401 en lugar de la imagen; solicita esa URL tú mismo y pasa la URL firmada a la que redirige.LA OBTENCIÓN ESTÁ CONFINADA A UN CONJUNTO DENOMINADO DE HOSTS en lugar de a la internet abierta, y la misma lista se vuelve a aplicar a cada salto de redirección, así como a la URL que envías, de modo que una URL en cualquier otro host, o una que redirige fuera de la lista, se rechaza antes de contactar a cualquier proveedor. Hoy esa lista es solo la entrega de recursos propia de Comfy: una URL firmada de `storage.googleapis.com` dentro de un bucket de recursos de Comfy, que es la forma a la que `/api/assets/{id}/content` te redirige. Un CDN de socio o un host https simple NO está en la lista.SE ESTÁN DESPLEGANDO DOS AMPLIACIONES Y AMBAS ESTÁN DESACTIVADAS DE FORMA PREDETERMINADA HOY. Se lanzan detrás de UN único interruptor y se habilitan juntas, así que trata todo lo de abajo como algo próximo, no como algo sobre lo que construir todavía: pregunta antes de confiar en cualquiera de las dos.LA PRIMERA es el bucket en el que `POST /customers/storage` firma tu subida. Hasta que el despliegue llegue a tu entorno, una URL de subida de ese endpoint se rechaza aquí, aunque el bucket es de Comfy y el host es el mismo, así que “subir a Comfy y luego pasar la URL” NO funciona todavía, y la forma que sí funciona es la URL firmada a la que redirige `/api/assets/{id}/content`.LA SEGUNDA SE HABILITA POR CUENTA en lugar de para todos a la vez, porque el bucket detrás de estos hosts es tuyo y no nuestro: incluso una vez que el interruptor anterior está activado, una cuenta que no tiene habilitados los medios entrantes de terceros se rechaza, y se le dice así con esas palabras en lugar de decirle que el host no es compatible. Pide a tu contacto de Comfy que lo habilite para tu cuenta. Además, admite estos hosts de almacenamiento de objetos de terceros, donde el bucket es tuyo y Router no hace ningún reclamo de propiedad sobre él: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` y `s3.<region>.amazonaws.com`, en la forma de estilo de ruta o con el prefijo `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) y Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, incluido el endpoint `oss-accelerate`). Esos son endpoints de almacenamiento de objetos específicamente: un endpoint de propósito general en el mismo dominio del proveedor, como un desencadenador de Alibaba Function Compute, no está en la lista y se rechaza.LO QUE SE HACE COINCIDIR ES LA FORMA DEL NOMBRE DE HOST, NO EL PROVEEDOR, así que nombrar a un proveedor arriba NO significa que se acepte cada URL que ese proveedor pueda emitir, y vale la pena mencionar directamente tres casos casi coincidentes, porque quien llama puede llegar razonablemente con cada uno de ellos. Un DOMINIO PERSONALIZADO de R2 (`cdn.example.com`) NO se acepta: Cloudflare documenta `pub-<hash>.r2.dev` como un nombre de host de depuración con límite de velocidad y en su lugar dirige el tráfico de producción a un dominio personalizado, pero un dominio personalizado no lleva nada en su nombre de host que lo identifique como R2, así que Router no puede distinguirlo de cualquier otro host y lo rechaza: prefirma el endpoint `<account>.r2.cloudflarestorage.com` o usa la forma `pub-<hash>.r2.dev`. El endpoint dualstack IPv6 de S3 (`s3.dualstack.<region>.amazonaws.com`) tampoco se acepta; usa el endpoint regional simple. Tampoco la zona DNS alternativa de Azure Blob (`<account>.z<N>.blob.storage.azure.net`); usa `<account>.blob.core.windows.net`. El rechazo que recibes nombra estas mismas formas, así que no tienes que venir aquí a leerlas.Los marcadores `<account>` y `pub-<hash>` de arriba muestran la forma con la que normalmente llegarás; no son una restricción de profundidad. La coincidencia se hace en el sufijo de dominio del almacenamiento de objetos, así que un nombre más profundo dentro del mismo espacio de nombres (`a.b.pub-<hash>.r2.dev`) también se acepta. Lo que NO se amplía por eso es el espacio de nombres en sí: el sufijo todavía tiene que ser uno de los enumerados.El ejemplo de abajo muestra solo la forma: un valor real también lleva los parámetros de consulta de firma, que se omiten deliberadamente aquí porque un ejemplo publicado vive en la especificación para siempre y una firma real es tanto una credencial filtrada como un enlace que deja de funcionar.Cada imagen está limitada a 25 MiB y las imágenes de una solicitud a 64 MiB en total. Hay dos excepciones. En ideogram/ideogram-4-5 Precise Edit (una llamada que envía `image`) donde `context_window` está disponible, cada imagen puede tener hasta 50 MB (50,000,000 bytes) y 67,108,864 píxeles, y las imágenes de una solicitud hasta 128 MiB en total. En una edición de gpt-image de OpenAI, cada imagen, máscara o marcado puede tener hasta 50 MB (50,000,000 bytes), y las imágenes de una solicitud hasta 170 MiB en total; ese total depende del presupuesto de memoria del despliegue, y el rechazo nombra el límite que se aplicó.

images

string[]

Imágenes fuente opcionales para la operación Generar. La primera es la fuente principal y las demás son referencias. Hasta cinco, o cuatro con una máscara.

magic_prompt

string

Generate only. Reescritura de prompt para texto a imagen. Los valores admitidos son auto, on y off. El valor predeterminado es auto.

mask

string

Una imagen, ya sea como una URL https que Router obtiene en nombre de quien llama o como un URI `data:image/<format>;base64,<payload>` que lleva los bytes en línea. Los tipos de imagen aceptados son png, webp y jpeg, y ese conjunto se APLICA en el momento de la resolución en lugar de dejarlo al proveedor: un svg, gif, avif o tiff se rechaza aquí, nombrando la imagen que enviaste, en lugar de convertirse en un error de socio a dos saltos de la causa.Prefiere la forma de URL. Un payload base64 se infla aproximadamente 4/3 y todo el cuerpo de la solicitud está limitado a 100 MiB, así que la forma en línea llega como máximo a una imagen de origen de unos 75 MB; una URL evita eso por completo. Los límites de medios por imagen y por solicitud indicados al final de esta descripción son más estrictos que el límite del cuerpo, así que, para una imagen de cualquier tamaño real, son lo primero que encontrarás.LA URL DEBE RESOLVERSE SIN TUS CREDENCIALES. Router la obtiene del lado del servidor y no envía ninguna credencial de quien llama con la solicitud, así que una URL prefirmada, una cuya firma está en la cadena de consulta, es la forma admitida. Un endpoint autenticado como `/api/assets/{id}/content` responde a Router con 401 en lugar de la imagen; solicita esa URL tú mismo y pasa la URL firmada a la que redirige.LA OBTENCIÓN ESTÁ CONFINADA A UN CONJUNTO DENOMINADO DE HOSTS en lugar de a la internet abierta, y la misma lista se vuelve a aplicar a cada salto de redirección, así como a la URL que envías, de modo que una URL en cualquier otro host, o una que redirige fuera de la lista, se rechaza antes de contactar a cualquier proveedor. Hoy esa lista es solo la entrega de recursos propia de Comfy: una URL firmada de `storage.googleapis.com` dentro de un bucket de recursos de Comfy, que es la forma a la que `/api/assets/{id}/content` te redirige. Un CDN de socio o un host https simple NO está en la lista.SE ESTÁN DESPLEGANDO DOS AMPLIACIONES Y AMBAS ESTÁN DESACTIVADAS DE FORMA PREDETERMINADA HOY. Se lanzan detrás de UN único interruptor y se habilitan juntas, así que trata todo lo de abajo como algo próximo, no como algo sobre lo que construir todavía: pregunta antes de confiar en cualquiera de las dos.LA PRIMERA es el bucket en el que `POST /customers/storage` firma tu subida. Hasta que el despliegue llegue a tu entorno, una URL de subida de ese endpoint se rechaza aquí, aunque el bucket es de Comfy y el host es el mismo, así que “subir a Comfy y luego pasar la URL” NO funciona todavía, y la forma que sí funciona es la URL firmada a la que redirige `/api/assets/{id}/content`.LA SEGUNDA SE HABILITA POR CUENTA en lugar de para todos a la vez, porque el bucket detrás de estos hosts es tuyo y no nuestro: incluso una vez que el interruptor anterior está activado, una cuenta que no tiene habilitados los medios entrantes de terceros se rechaza, y se le dice así con esas palabras en lugar de decirle que el host no es compatible. Pide a tu contacto de Comfy que lo habilite para tu cuenta. Además, admite estos hosts de almacenamiento de objetos de terceros, donde el bucket es tuyo y Router no hace ningún reclamo de propiedad sobre él: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` y `s3.<region>.amazonaws.com`, en la forma de estilo de ruta o con el prefijo `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) y Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, incluido el endpoint `oss-accelerate`). Esos son endpoints de almacenamiento de objetos específicamente: un endpoint de propósito general en el mismo dominio del proveedor, como un desencadenador de Alibaba Function Compute, no está en la lista y se rechaza.LO QUE SE HACE COINCIDIR ES LA FORMA DEL NOMBRE DE HOST, NO EL PROVEEDOR, así que nombrar a un proveedor arriba NO significa que se acepte cada URL que ese proveedor pueda emitir, y vale la pena mencionar directamente tres casos casi coincidentes, porque quien llama puede llegar razonablemente con cada uno de ellos. Un DOMINIO PERSONALIZADO de R2 (`cdn.example.com`) NO se acepta: Cloudflare documenta `pub-<hash>.r2.dev` como un nombre de host de depuración con límite de velocidad y en su lugar dirige el tráfico de producción a un dominio personalizado, pero un dominio personalizado no lleva nada en su nombre de host que lo identifique como R2, así que Router no puede distinguirlo de cualquier otro host y lo rechaza: prefirma el endpoint `<account>.r2.cloudflarestorage.com` o usa la forma `pub-<hash>.r2.dev`. El endpoint dualstack IPv6 de S3 (`s3.dualstack.<region>.amazonaws.com`) tampoco se acepta; usa el endpoint regional simple. Tampoco la zona DNS alternativa de Azure Blob (`<account>.z<N>.blob.storage.azure.net`); usa `<account>.blob.core.windows.net`. El rechazo que recibes nombra estas mismas formas, así que no tienes que venir aquí a leerlas.Los marcadores `<account>` y `pub-<hash>` de arriba muestran la forma con la que normalmente llegarás; no son una restricción de profundidad. La coincidencia se hace en el sufijo de dominio del almacenamiento de objetos, así que un nombre más profundo dentro del mismo espacio de nombres (`a.b.pub-<hash>.r2.dev`) también se acepta. Lo que NO se amplía por eso es el espacio de nombres en sí: el sufijo todavía tiene que ser uno de los enumerados.El ejemplo de abajo muestra solo la forma: un valor real también lleva los parámetros de consulta de firma, que se omiten deliberadamente aquí porque un ejemplo publicado vive en la especificación para siempre y una firma real es tanto una credencial filtrada como un enlace que deja de funcionar.Cada imagen está limitada a 25 MiB y las imágenes de una solicitud a 64 MiB en total. Hay dos excepciones. En ideogram/ideogram-4-5 Precise Edit (una llamada que envía `image`) donde `context_window` está disponible, cada imagen puede tener hasta 50 MB (50,000,000 bytes) y 67,108,864 píxeles, y las imágenes de una solicitud hasta 128 MiB en total. En una edición de gpt-image de OpenAI, cada imagen, máscara o marcado puede tener hasta 50 MB (50,000,000 bytes), y las imágenes de una solicitud hasta 170 MiB en total; ese total depende del presupuesto de memoria del despliegue, y el rechazo nombra el límite que se aplicó.

num_images

integer

predeterminado:"1"

Número de imágenes a devolver. Cada una genera un cargo.Rango: `1` a `8`

prompt

string

requerido

La instrucción o descripción para la imagen, de 1 a 10,000 caracteres.

quality

string

Nivel de calidad, que determina la tarifa facturada. Con imágenes fuente: very_low, low, medium o high (predeterminado: medium). Sin imágenes fuente: low, medium o high (predeterminado: high); el sistema rechaza very_low en una solicitud de texto a imagen. Con high, una solicitud con imágenes fuente se factura al precio de edición, que es más alto.Posibles valores: `very_low`, `low`, `medium`, `high`

reference_images

string[]

Imágenes de referencia opcionales para Precise Edit; requiere `image`. Hasta cuatro, o tres con una máscara.

seed

integer

Semilla para resultados reproducibles.Rango: `0` a `2147483647`

size

string

Solo generar. Tamaño de salida. auto (predeterminado), source (requiere imágenes) o WIDTHxHEIGHT. Omítelo cuando envíes una máscara; el sistema rechaza una solicitud que establece ambos.

Generado a partir del esquema que el Router sirve en `GET /v2/models/ideogram/ideogram-4-5/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

data

object[]

Las imágenes generadas.

data[].is_image_safe

boolean

Indica si la imagen se considera segura. Usa únicamente imágenes en las que este valor sea verdadero.

data[].prompt

string

El prompt utilizado para generar esta imagen.

data[].resolution

string

La resolución de la imagen generada.

data[].seed

integer

La semilla utilizada para esta imagen.

data[].url

string

URL de la imagen generada.

generation_id

string

El identificador de la generación.

seed

integer

La semilla utilizada para la generación.

## Ejemplos

### Entrada
    
    
    {
      "prompt": "A poster for a jazz festival, bold typography, warm colours",
      "quality": "low"
    }
    

### Salida
    
    
    {
      "data": [
        {
          "is_image_safe": true,
          "prompt": "A poster for a jazz festival, bold typography, warm colours",
          "resolution": "2048x2048",
          "seed": 918273645,
          "url": "https://example.invalid/ideogram/ideogram-4-5/generated.png"
        }
      ],
      "generation_id": "gen_0123456789",
      "seed": 918273645
    }
    

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

Última modificación el 22 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/ideogram/ideogram-4-5/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/ideogram/ideogram-4-5/code)

[Higgsfield Kling 3 Pro](https://docs.comfy.org/es/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code)[Ideogram 4.6](https://docs.comfy.org/es/development/comfy-router/models/ideogram/ideogram-4-6/code)
