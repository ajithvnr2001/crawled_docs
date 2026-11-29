---
url: https://docs.comfy.org/es/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code/
title: Usa Dreamina Seedance 2.0 260128 con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-29T16:04:46.957905+00:00
---

# Usa Dreamina Seedance 2.0 260128 con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code/

## En esta página

Volver arriba

  * Inicio rápido
  * Proveedores de servicio
  * Esquema
    * Entrada
    * Salida
  * Ejemplos
    * Entrada
    * Salida
  * Antes de lanzar



BytePlus

# Usa Dreamina Seedance 2.0 260128 con Comfy Router

Copiar páginaCopiar página

Llama a byteplus/dreamina-seedance-2-0-260128 con Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `byteplus/dreamina-seedance-2-0-260128`, servida por Comfy Router desde BytePlus. **Entrada:** Texto, Imagen, Video, Audio · **Salida:** Video + Audio

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada por HTTP sin procesar. **ID del modelo:** `byteplus/dreamina-seedance-2-0-260128` **Endpoint:** `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128`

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
            "byteplus/dreamina-seedance-2-0-260128",
            {
                "content": [
                    {
                        "text": "A red fox trotting through a snowy pine forest",
                        "type": "text",
                    },
                ],
                "duration": 5,
                "ratio": "16:9",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza en los reintentos automáticos.
    const { data } = await comfy.models.run("byteplus/dreamina-seedance-2-0-260128", {
      content: [
        {
          text: "A red fox trotting through a snowy pine forest",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) recorre el estado, la cancelación y la recogida.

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
                "byteplus/dreamina-seedance-2-0-260128",
                {
                    "content": [
                        {
                            "text": "A red fox trotting through a snowy pine forest",
                            "type": "text",
                        },
                    ],
                    "duration": 5,
                    "ratio": "16:9",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # junto con el ID del modelo, es todo lo que necesita otro proceso
    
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
    const handle = await comfy.models.submit("byteplus/dreamina-seedance-2-0-260128", {
      content: [
        {
          text: "A red fox trotting through a snowy pine forest",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // junto con el ID del modelo, es todo lo que necesita otro proceso
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud fallida o cancelada se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras sigue en ejecución.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Proveedores de servicio

Comfy Router sirve este modelo directamente, a menos que la solicitud indique otro proveedor. Los proveedores siguientes también lo sirven, en el mismo endpoint y con el mismo ID de modelo, seleccionados con el parámetro de consulta `model_provider`.

  * **Comfy** (predeterminado): `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128`
  * **fal** , como `fal/fal-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=fal`
  * **Higgsfield** , como `higgsfield/higgsfield-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=higgsfield`
  * **Pika** , como `pika/pika-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=pika`
  * **Runware** , como `runware/runware-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=runware`
  * **WaveSpeed** , como `wavespeed/wavespeed-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=wavespeed`

`strict_mode` es falso de forma predeterminada, así que Router traduce el cuerpo de la solicitud nativo documentado en esta página al esquema propio del proveedor y traduce la respuesta de vuelta. Consulta [`model_provider`, `strict_mode` y `fallback_provider`](https://docs.comfy.org/es/development/comfy-router/reference#post-v2modelsprovidermodel) en la Referencia de la API, y [Proveedores de servicio](https://docs.comfy.org/es/development/comfy-router/providers) para ver todos los modelos enrutados de esta manera.

## Esquema

### Entrada

callback_url

string (uri)

Se ignora. Se acepta por compatibilidad con la forma de la solicitud de BytePlus, pero se elimina antes de enviar la tarea, así que nunca se envía un callback; en su lugar, consulta el estado de la tarea en la ruta correspondiente para obtener el resultado.Formato: `uri`

content

object[]

requerido

El contenido de entrada que el modelo usará para generar un video

content[].audio_url

object

Objeto de audio de entrada. Solo Seedance 2.5, 2.0, 2.0 fast y 2.0 mini admiten entrada de audio. Seedance 2.0, 2.0 fast y 2.0 mini no pueden usar solo audio: deben incluir al menos 1 imagen o video; Seedance 2.5 admite entrada solo de audio.

content[].audio_url.url

string

requerido

URL del audio, codificación Base64 o Asset ID. URL del audio: URL pública del audio (wav, mp3). Base64: Formato data:audio/<format>;base64,<content> Asset ID: Formato asset://<ASSET_ID>

content[].draft_task

object

Solo Seedance 2.5. La tarea Draft que se renderizará como video final. Debe ser el único elemento de contenido. El video final reutiliza el prompt, los recursos de entrada, la duración, la relación, la semilla, generate_audio y omni_reference_task_type de la tarea Draft; no los envíes de nuevo. Define la resolución en esta solicitud para el nivel de salida del final, incluido 4k; si se omite, el final es 1080p.

content[].draft_task.id

string

requerido

El ID de tarea devuelto cuando se creó el video Draft con `draft` establecido en true.

content[].image_url

object

content[].image_url.url

string

requerido

Contenido de imagen para la generación de imagen a video (cuando type es “image_url”) URL de la imagen: Asegúrate de que la URL de la imagen sea accesible. Contenido codificado en Base64: El formato debe ser data:image/<format>;base64,<content> Asset ID: Formato asset://<ASSET_ID>

content[].role

string

El rol/posición del elemento de contenido. Para imágenes: first_frame, last_frame o reference_image. Para videos: reference_video (solo Seedance 2.5, 2.0, 2.0 fast y 2.0 mini). Para audio: reference_audio (solo Seedance 2.5, 2.0, 2.0 fast y 2.0 mini).Valores posibles: `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`

content[].text

string

La información de texto de entrada para el modelo. Incluye el prompt de texto y parámetros opcionales.Prompt de texto (requerido): Descripción del video que se va a generar usando caracteres chinos e ingleses.Parámetros (opcionales): Agrega —[parameters] después del prompt de texto para controlar las especificaciones del video:

  * —resolution (—rs): 480p, 720p, 1080p (predeterminado: 720p)
  * —ratio (—rt): 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 9:21, adaptive (predeterminado: 16:9 o adaptive)
  * —duration (—dur): 3-12 segundos (predeterminado: 5)
  * —framepersecond (—fps): 24 (predeterminado: 24)
  * —watermark (—wm): true/false (predeterminado: false)
  * —seed (—seed): -1 a 2^32-1 (predeterminado: -1)
  * —camerafixed (—cf): true/false (predeterminado: false)

Ejemplo: “A beautiful landscape —ratio 16:9 —resolution 720p —duration 5”Límite de protección del lado de Comfy, no una restricción de BytePlus. BytePlus no publica un límite de longitud de texto y aceptó 40,000 caracteres en pruebas (2026-09-17). Cuenta caracteres, no bytes, así que un prompt multibyte puede ser varias veces de este tamaño en el envío. Limita este campo, no la solicitud: `content` es un arreglo, y el límite de cuerpo por solicitud es lo que limita todo el documento. Comfy Router (/v2/models/byteplus/{model}) es la superficie que lo aplica; en una llamada directa a v1 /proxy responde el validador propio de BytePlus. Se establece muy por encima del tráfico real para que nunca intervenga en un prompt genuino: auméntalo si un cliente necesita más.

content[].type

string

requerido

El tipo de contenido de entradaValores posibles: `text`, `image_url`, `video_url`, `audio_url`, `draft_task`

content[].video_url

object

Objeto de video de entrada. Solo Seedance 2.5, 2.0, 2.0 fast y 2.0 mini admiten entrada de video.

content[].video_url.url

string

requerido

URL del video o Asset ID. URL del video: URL pública del video (mp4, mov). Asset ID: Formato asset://<ASSET_ID>

draft

boolean

predeterminado:"false"

Solo Seedance 2.5. Genera un video Draft en 480p; la resolución debe ser 480p. Pasa el ID de tarea devuelto en un elemento de contenido `draft_task` para renderizar el video final. Esa solicitud define la resolución del final, incluido 4k; si se omite la resolución, el final es 1080p. El ID de la tarea Draft sigue siendo válido durante 7 días.

duration

integer

Duración del video en segundos. Seedance 2.0, 2.0 fast y 2.0 mini: [4,15] o -1 (automático).Valores posibles: `-1`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

execution_expires_after

integer

Umbral de tiempo de espera de la tarea en segundos. Predeterminado 172800 (48h). Rango: [3600, 259200].Rango: `3600` a `259200`

generate_audio

boolean

predeterminado:"true"

Compatible con Seedance 2.5, 2.0, 2.0 fast y 2.0 mini. Indica si el video generado incluye audio sincronizado con las imágenes. true: El modelo genera un video con audio sincronizado. false: El modelo genera un video silencioso. En los modelos que lo admiten, el proveedor verifica el contenido de la pista de audio generada por separado del video; un rechazo ahí se informa como `content_policy_violation` y, como el audio cambia en cada ejecución, puede ser intermitente para una entrada que el proveedor acepta en otros casos. Envía `false` para obtener un video silencioso si eso ocurre; esto solo ayuda cuando el audio fue la modalidad rechazada, que una respuesta síncrona del Router nombra como `refusal_subject: output_audio` (una solicitud en cola todavía no lo identifica). Un render final de Seedance 2.5 hereda `generate_audio` de su tarea Draft, así que en su lugar vuelve a crear el Draft con `false`.

model

string

El ID del modelo que se va a llamar. Modelos admitidos: seedance-1-0-pro-250528, seedance-1-0-pro-fast-251015, dreamina-seedance-2-0-260128, dreamina-seedance-2-0-fast-260128, dreamina-seedance-2-0-mini y dreamina-seedance-2-5-260628. Una llamada v1 directa a POST /proxy/byteplus/api/v3/contents/generations/tasks DEBE incluirlo: el proxy rechaza con un 400 cualquier otro valor y también su omisión. NO está en la lista `required` de este esquema porque Comfy Router lo rellena desde el segmento de ruta `{model}` de /v2/models/byteplus/{model}, así que quien llama al Router lo omite.

omni_reference_task_type

string

Solo Seedance 2.5. La tarea para la que se usa el medio de referencia. Omitirlo significa auto: el modelo infiere la tarea a partir del prompt y del medio de referencia, y un ajuste que entre en conflicto con su lectura (como `duration` o `ratio` en lo que interpreta como una edición) solo se resuelve después de que la generación haya comenzado, lo cual se factura. reference: Genera un video nuevo con la `duration` solicitada, guiado por las imágenes, videos y audio de referencia. edit: Modifica el video de referencia conectada. La salida conserva la duración y la relación de aspecto del clip de origen, así que envía `duration: -1` y omite `ratio` (o envía `adaptive`). extend: Continúa el video de referencia. La salida es solo el segmento recién generado, con la `duration` solicitada; su relación de aspecto sigue la del clip. El proveedor valida un valor explícito al enviar (`InvalidParameter.TaskTypeConstraint` / `TaskTypeMismatch`), así que un valor que no encaje con la solicitud falla antes de que empiece la generación y no se factura; auto no tiene esa comprobación. Esa comprobación se ejecuta solo en la ruta nativa de BytePlus: una ruta alternativa de proveedor (en el fallback, o elegida con `model_provider`) no tiene campo de tipo de tarea, descarta el valor y ese proveedor infiere la tarea por sí mismo, como con auto. El descarte se informa en `X-Comfy-Router-Dropped-Params`, en la respuesta de la ruta de ejecución síncrona y en el `201` del envío en cola. La ruta en cola no tiene fallback, así que solo llega a una ruta alternativa mediante `model_provider`.Valores posibles: `reference`, `edit`, `extend`

output_format

string

predeterminado:"\"mp4\""

Solo Seedance 2.5. Formato de contenedor del video de salida. mp4: Contenedor de uso general (H.264/AAC, yuv420p) con amplia compatibilidad y menor tamaño de archivo. mov: Contenedor profesional (H.264 High 4:4:4 Predictive/PCM, yuv444p) con alta precisión de color, adecuado para posproducción; mayor tamaño de archivo.Valores posibles: `mp4`, `mov`

ratio

string

Relación de aspecto del video generado. Predeterminado de Seedance 2.0, 2.0 fast y 2.0 mini: adaptive. Generación de primer fotograma / primer y último fotograma de Seedance 2.5: la salida sigue la relación de aspecto del primer fotograma, así que solo se acepta `adaptive` (u omitir el campo); una relación concreta se rechaza con un 400 antes del despacho. Seedance 2.0 acepta una relación concreta en esos modos.Valores posibles: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9`, `9:21`, `adaptive`

resolution

string

Resolución del video. Predeterminado de Seedance 2.5, 2.0, 2.0 fast y 2.0 mini, 1.0 lite: 720p. Predeterminado de Seedance 1.0 pro y pro-fast: 1080p. Nota: Seedance 2.0, 2.0 fast y 2.0 mini no admiten 1080p. Seedance 2.5 admite 480p, 720p, 1080p y 4k.Valores posibles: `480p`, `720p`, `1080p`, `4k`

return_last_frame

boolean

predeterminado:"false"

Indica si se devuelve la imagen del último fotograma del video generado. true: Devuelve la imagen del último fotograma del video generado. Después de establecer este parámetro en true, puedes obtener la imagen del último fotograma llamando a la operación de consulta de información de una tarea de generación de video. La imagen del último fotograma está en formato PNG, con un ancho y alto en píxeles coherentes con los del video generado, y no contiene marcas de agua. Usar este parámetro permite generar varios videos consecutivos: el último fotograma del video generado anteriormente se usa como primer fotograma de la siguiente tarea de video, lo que permite generar rápidamente varios videos consecutivos. false: No devuelve la imagen del último fotograma del video generado.

seed

integer

Entero de semilla para controlar la aleatoriedad. Rango: [-1, 2^32-1]. -1 usa una semilla aleatoria.Rango: `-1` a `4294967295`

service_tier

string

Nivel de servicio para el procesamiento. Seedance 2.5, 2.0 y 2.0 fast no admiten flex (inferencia sin conexión).Valores posibles: `default`, `flex`

watermark

boolean

predeterminado:"false"

Indica si el video generado incluye una marca de agua.

Generado a partir del esquema que el Router sirve en `GET /v2/models/byteplus/dreamina-seedance-2-0-260128/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

content

object

El resultado después de que se completa la tarea de generación de video, que contiene la URL de descarga del video de salida y, cuando BytePlus la devuelve, la URL de descarga de su último fotograma. Tanto `video_url` como `last_frame_url` se VUELVEN A ALOJAR en el almacenamiento de Comfy; cualquier otro campo aquí es propio de BytePlus. Admite null: BytePlus borra las URL 24 horas después de la tarea, y un documento de tarea exitosa consultado después de eso puede traer `content` ausente o null.

content.last_frame_url

string

URL de descarga del último fotograma del video generado, devuelta cuando la solicitud establece `return_last_frame`. No infieras el formato de imagen a partir de esta URL: BytePlus documenta el último fotograma como PNG del lado de la solicitud, Router vuelve a alojar los bytes que recibe y les asigna un tipo a partir del Content-Type del origen o de una inspección del contenido, y `image/jpeg` es solo el último recurso cuando ambos fallan. Router vuelve a alojar el último fotograma en el almacenamiento de Comfy y reescribe este campo, así que normalmente es una URL firmada por Comfy válida hasta 24 horas: firmada por 24 horas al emitirse y reproducida desde una memo de 23 horas, por lo que una consulta posterior puede devolver una con tan solo una hora de vigencia. Cuando no se pudo realizar el re-alojamiento, el campo conserva la URL propia de BytePlus, que BytePlus borra 24 horas después de la tarea. En cualquier caso el enlace caduca, así que descarga el fotograma en lugar de guardar la URL.

content.output_format

string

Formato de contenedor del video generado (mp4 o mov), cuando BytePlus lo anida dentro de `content`. Los modelos Seedance suelen devolverlo como un hermano de NIVEL SUPERIOR de `content`; consulta el campo `output_format` de nivel superior, y Router lee el que esté presente de los dos.

content.upstream_expires_at

string (date-time)

Hora RFC 3339 en la que las URL del origen dejan de funcionar: el primer tiempo de firma más la validez que las propias URL llevan, nunca posterior al `updated_at` de la tarea más 24 horas (la vida documentada de las URL de BytePlus) cuando `updated_at` está presente; de lo contrario, el `updated_at` de la tarea más 24 horas. Presente solo cuando lo está `upstream_video_url` o `upstream_last_frame_url`, y se omite cuando ninguna de las dos fuentes da una hora. No está relacionado con la vigencia de `video_url` / `last_frame_url` re-alojadas.Formato: `date-time`

content.upstream_last_frame_url

string

URL de descarga propia de BytePlus para el último fotograma, devuelta byte por byte junto a la `last_frame_url` re-alojada, en los mismos términos que `upstream_video_url`: solo espacios de trabajo con opt-in, solo Seedance 2.x, ausente una vez que BytePlus la borra, y una credencial de portador hasta `upstream_expires_at`.

content.upstream_video_url

string

URL de descarga propia de BytePlus para el video de salida, devuelta byte por byte junto a la `video_url` re-alojada. Presente SOLO en tareas de Seedance 2.x consultadas por un espacio de trabajo en el que Comfy ha hecho opt-in del lado del servidor (no existe un parámetro de solicitud); ausente para todos los demás, incluida una credencial que no resuelve a ningún espacio de trabajo (como una clave API clásica no vinculada a uno), y ausente una vez que BytePlus borra sus URL 24 horas después de la generación. Es una URL prefirmada de almacenamiento de objetos y, por lo tanto, una credencial de portador: cualquiera que la tenga puede descargar el video hasta que caduque, así que trátala como un secreto. Caduca en `upstream_expires_at`, y en Seedance 2.5 BytePlus la limita a 100 descargas, una de las cuales consume el propio re-alojamiento de Router.

content.video_url

string

URL de descarga del video de salida. Router vuelve a alojar el video en el almacenamiento de Comfy y reescribe este campo, así que normalmente es una URL firmada por Comfy válida hasta 24 horas: firmada por 24 horas al emitirse y reproducida desde una memo de 23 horas, por lo que una consulta posterior puede devolver una con tan solo una hora de vigencia. Cuando no se pudo realizar el re-alojamiento, el campo conserva la URL propia de BytePlus, que BytePlus borra 24 horas después de la tarea y limita a 100 descargas en algunos modelos. En cualquier caso el enlace caduca, así que descarga el video en lugar de guardar la URL.

created_at

integer

La hora en que se creó la tarea. El valor es una marca de tiempo UNIX en segundos.

duration

number

La duración del video generado en segundos. Se declara como un número en lugar de un entero porque BytePlus no es consistente al respecto: se han observado tareas de video que devuelven segundos enteros y otras superficies hermanas de BytePlus reportan duraciones fraccionarias, así que un cliente no debe asumir un valor entero. Campo propio de BytePlus, devuelto en las tareas de video exitosas y reenviado sin cambios.

error

object

La información del error. Si la tarea tiene éxito, se devuelve null. Si la tarea falla, se devuelve la información del error.

error.code

string

Código de error de ModelArk del origen. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected y OutputAudioSensitiveContentDetected identifican rechazos por políticas de contenido. Una familia puede tener un motivo separado por puntos, como InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation u OutputImageSensitiveContentDetected.DeepFake. Esta es una cadena abierta, no un enum: otros códigos describen fallos de validación y del proveedor. Router reconoce las familias de políticas en envoltorios de error HTTP 400 y en respuestas HTTP 200 de tarea fallida sin sobrescribir los fallos de transporte.

error.message

string

El mensaje de error

id

string

El ID de la tarea de generación de video

model

string

El nombre y la versión del modelo que usa la tarea

output_format

string

Formato de contenedor del video generado (mp4 o mov), que se devuelve en el NIVEL SUPERIOR como hermano de `content`: aquí es donde la consulta de la tarea de video de Seedance lo devuelve. Es un campo propio de BytePlus, reenviado sin cambios.

resolution

string

La resolución del video generado, por ejemplo `1080p`. Es un campo propio de BytePlus, que se devuelve en las tareas de video exitosas y se reenvía sin cambios.

seed

integer

La semilla de generación que realmente se usó para la tarea. Es un campo propio de BytePlus, que se devuelve en las tareas de video exitosas y se reenvía sin cambios.Formato: `int64`

status

string

El estado de la tareaValores posibles: `queued`, `running`, `cancelled`, `succeeded`, `failed`, `expired`

updated_at

integer

La hora en que la tarea se actualizó por última vez. El valor es una marca de tiempo UNIX en segundos.

usage

object

El uso de tokens de la solicitud

usage.completion_tokens

integer

La cantidad de tokens generados por el modelo

usage.total_tokens

integer

En el modelo de generación de video, la cantidad de tokens de entrada no se calcula y es 0 por defecto. Por lo tanto, total_tokens = completion_tokens.

## Ejemplos

### Entrada
    
    
    {
      "content": [
        {
          "text": "A red fox trotting through a snowy pine forest",
          "type": "text"
        }
      ],
      "duration": 5,
      "ratio": "16:9",
      "resolution": "720p"
    }
    

### Salida
    
    
    {
      "content": {
        "last_frame_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/last-frame",
        "video_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/generated.mp4"
      },
      "created_at": 1767225600,
      "duration": 5,
      "error": null,
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "model": "dreamina-seedance-2-0-260128",
      "output_format": "mp4",
      "resolution": "1080p",
      "seed": 1234567890123,
      "status": "succeeded",
      "updated_at": 1767225730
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)

[Video Edit Replace Background](https://docs.comfy.org/es/development/comfy-router/models/bria/video-edit-replace-background/code)[Dreamina Seedance 2.0 Fast 260128](https://docs.comfy.org/es/development/comfy-router/models/byteplus/dreamina-seedance-2-0-fast-260128/code)
