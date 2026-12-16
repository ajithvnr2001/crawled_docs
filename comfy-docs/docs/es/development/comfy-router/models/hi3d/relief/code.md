---
url: https://docs.comfy.org/es/development/comfy-router/models/hi3d/relief/code/
title: Usar Relief con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:33.479426+00:00
---

# Usar Relief con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/hi3d/relief/code/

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

# Usar Relief con Comfy Router

Copiar páginaCopiar página

Llama a hi3d/relief mediante Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de la API para `hi3d/relief`, servida por Comfy Router desde Hi3d. **Entrada:** Imagen · **Salida:** Imagen + 3D

Este modelo solo funciona mediante cola. Envía la solicitud a `POST https://api.comfy.org/v2/models/hi3d/relief/requests` y consulta el resultado periódicamente, como lo hacen los fragmentos de código de abajo. La ruta síncrona (`POST /v2/models/hi3d/relief`) responde `403` / `not_enabled`. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) explica el estado, la cancelación y la obtención de resultados.

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada por HTTP directo. **ID del modelo:** `hi3d/relief` **Endpoint:** `POST https://api.comfy.org/v2/models/hi3d/relief/requests` Router responde `201` con un `request_id` en cuanto se admite la ejecución; puedes recoger el resultado cuando esté listo, ya sea desde este proceso o desde otro.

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
                "hi3d/relief",
                {
                    "format": "3",
                    "image": "https://example.invalid/hi3d/logo.png",
                    "model_type": "pro",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que otro proceso necesita
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # El payload propio del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o fue cancelada lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza para los reintentos automáticos.
    const handle = await comfy.models.submit("hi3d/relief", {
      format: "3",
      image: "https://example.invalid/hi3d/logo.png",
      model_type: "pro",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que otro proceso necesita
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o fue cancelada se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/hi3d/relief/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"format\": \"3\", \"image\": \"https://example.invalid/hi3d/logo.png\", \"model_type\": \"pro\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/hi3d/relief/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo del estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/hi3d/relief/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

degree_rmbg

number

Fuerza de la eliminación de fondo. Solo con rmbg 1.

format

string

Formato de salida. 1 exr, 2 png, 3 stl, 4 glb, 5 3mf, 6 bmp, 7 obj.Valores posibles: `1`, `2`, `3`, `4`, `5`, `6`, `7`

height_relief

number

Alto del relieve.

image

string

requerido

Una imagen, ya sea como una URL https que Router obtiene en nombre de quien llama o como un URI `data:image/<format>;base64,<payload>` que lleva los bytes en línea. Los tipos de imagen aceptados son png, webp y jpeg, y ese conjunto SE APLICA en el momento de resolver en lugar de dejarlo al proveedor: un svg, gif, avif o tiff se rechaza aquí, nombrando la imagen que enviaste, en lugar de convertirse en un error de socio a dos saltos de la causa. Prefiere la forma de URL. Una carga útil base64 se infla aproximadamente 4/3 y todo el cuerpo de la solicitud está limitado a 100 MiB, así que la forma en línea llega a un máximo cercano a una imagen de origen de 75 MB; una URL evita eso por completo. Los límites de medios por imagen y por solicitud indicados al final de esta descripción son más estrictos que el límite del cuerpo, así que para una imagen de cualquier tamaño real son lo que encuentras primero. LA URL DEBE RESOLVERSE SIN TUS CREDENCIALES. Router la obtiene del lado del servidor y no envía ninguna credencial de quien llama con la solicitud, así que una URL prefirmada (una cuya firma está en la cadena de consulta) es la forma admitida. Un endpoint autenticado como `/api/assets/{id}/content` responde a Router con 401 en lugar de la imagen; solicita esa URL tú mismo y pasa la URL firmada a la que redirige. LA OBTENCIÓN ESTÁ CONFINADA A UN CONJUNTO DENOMINADO DE HOSTS en lugar de a la internet abierta, y la misma lista se vuelve a aplicar a cada salto de redirección, así como a la URL que envías, de modo que una URL en cualquier otro host, o una que redirige fuera de la lista, se rechaza antes de contactar a cualquier proveedor. Hoy esa lista es solo la entrega de recursos propia de Comfy: una URL firmada de `storage.googleapis.com` bajo un bucket de recursos de Comfy, que es la forma a la que te redirige `/api/assets/{id}/content`. Un CDN de socio o un host https simple NO están en la lista. DOS AMPLIACIONES SE ESTÁN IMPLEMENTANDO Y AMBAS ESTÁN DESACTIVADAS POR DEFECTO HOY. Se lanzan detrás de UN interruptor y se habilitan juntas, así que trata todo lo siguiente como algo próximo y no como algo sobre lo que construir todavía: pregunta antes de confiar en cualquiera de las dos. LA PRIMERA es el bucket en el que `POST /customers/storage` firma tu carga. Hasta que la implementación llegue a tu entorno, una URL de carga de ese endpoint se rechaza aquí, aunque el bucket es de Comfy y el host es el mismo, así que “subir a Comfy, luego pasar la URL” NO funciona todavía, y la forma que sí funciona es la URL firmada a la que redirige `/api/assets/{id}/content`. LA SEGUNDA SE HABILITA POR CUENTA en lugar de para todos a la vez, porque el bucket detrás de estos hosts es tuyo y no nuestro: incluso una vez que el interruptor anterior está activado, una cuenta que no tiene habilitados los medios entrantes de terceros se rechaza, y se le indica con esas palabras en lugar de decirle que el host no es compatible. Pide a tu contacto de Comfy que la habilite para tu cuenta. Además, admite estos hosts de almacenamiento de objetos de terceros, donde el bucket es tuyo y Router no reclama propiedad sobre él: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` y `s3.<region>.amazonaws.com`, ya sea en la forma path-style o con el prefijo `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) y Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, incluido el endpoint `oss-accelerate`). Esos son endpoints de almacenamiento de objetos específicamente: un endpoint de propósito general en el mismo dominio del proveedor, como un desencadenador de Alibaba Function Compute, no está en la lista y se rechaza. LO QUE SE COINCIDE ES LA FORMA DEL NOMBRE DE HOST, NO EL PROVEEDOR, así que nombrar un proveedor anterior NO significa que se acepte cada URL que ese proveedor pueda emitir, y tres casos cercanos pero fallidos merecen mencionarse directamente porque quien llama puede llegar razonablemente con cada uno de ellos. Un DOMINIO PERSONALIZADO de R2 (`cdn.example.com`) NO se acepta: Cloudflare documenta `pub-<hash>.r2.dev` como un nombre de host de depuración con límite de velocidad y dirige el tráfico de producción a un dominio personalizado, pero un dominio personalizado no lleva nada en su nombre de host que lo identifique como R2, así que Router no puede distinguirlo de cualquier otro host y lo rechaza: prefirma el endpoint `<account>.r2.cloudflarestorage.com` o usa la forma `pub-<hash>.r2.dev`. El endpoint dualstack IPv6 de S3 (`s3.dualstack.<region>.amazonaws.com`) tampoco se acepta; usa el endpoint regional simple. Tampoco la zona DNS alternativa de Azure Blob (`<account>.z<N>.blob.storage.azure.net`); usa `<account>.blob.core.windows.net`. El rechazo que recibes nombra estas mismas formas, así que no tienes que venir aquí a leerlas. Los marcadores `<account>` y `pub-<hash>` anteriores muestran la forma con la que normalmente llegarás; no son una restricción de profundidad. La coincidencia es por el sufijo del dominio de almacenamiento de objetos, así que un nombre más profundo bajo el mismo espacio de nombres (`a.b.pub-<hash>.r2.dev`) también se acepta. Lo que NO se amplía con eso es el espacio de nombres en sí: el sufijo todavía tiene que ser uno de los enumerados. El ejemplo siguiente muestra solo la forma: un valor real también lleva los parámetros de consulta de firma, que se omiten deliberadamente aquí porque un ejemplo publicado vive en la especificación para siempre y una firma real es tanto una credencial filtrada como un enlace que deja de funcionar. Cada imagen está limitada a 25 MiB y las imágenes de una solicitud a 64 MiB en total. Hay dos excepciones. En ideogram/ideogram-4-5 Precise Edit (una llamada que envía `image`) donde `context_window` está disponible, cada imagen puede ser de hasta 50 MB (50,000,000 bytes) y 67,108,864 píxeles, y las imágenes de una solicitud de hasta 128 MiB en total. En una edición de gpt-image de OpenAI, cada imagen, máscara o marcado puede ser de hasta 50 MB (50,000,000 bytes), y las imágenes de una solicitud de hasta 170 MiB en total; ese total depende del presupuesto de memoria del despliegue, y el rechazo nombra el límite que se aplicó.

model_type

string

predeterminado:"\"pro\""

Modelo de relieve. Ambos se cobran igual. Por defecto es pro.Valores posibles: `base`, `pro`

rmbg

string

1 elimina el fondo de la entrada, 0 lo conserva. Por defecto es 1.Valores posibles: `0`, `1`

sculpmode

string

0 en relieve (predeterminado) o 1 grabado.Valores posibles: `0`, `1`

shape_base

string

Forma base, 0 cuadrado o 1 círculo. Solo con rmbg 0.Valores posibles: `0`, `1`

thickness_base

number

Grosor base en mm. Solo con rmbg 0.

width

number

Ancho en mm.

Generado a partir del esquema que Router sirve en `GET /v2/models/hi3d/relief/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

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

URL del archivo de resultado. Válida durante una hora.

msg

string

## Ejemplos

### Entrada
    
    
    {
      "format": "3",
      "image": "https://example.invalid/hi3d/logo.png",
      "model_type": "pro"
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/hi3d/relief/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/hi3d/relief/code)

[Multicolor](https://docs.comfy.org/es/development/comfy-router/models/hi3d/multicolor/code)[Split](https://docs.comfy.org/es/development/comfy-router/models/hi3d/split/code)
