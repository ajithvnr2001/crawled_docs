---
url: https://docs.comfy.org/es/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code/
title: Usa Gemini 3.8 Flash Lite TTS con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:35.069878+00:00
---

# Usa Gemini 3.8 Flash Lite TTS con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code/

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



Google

# Usa Gemini 3.8 Flash Lite TTS con Comfy Router

Copiar páginaCopiar página

Llama a vertexai/gemini-3.8-flash-lite-tts con Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de la API para `vertexai/gemini-3.8-flash-lite-tts`, servido por Comfy Router desde Google. **Entrada:** Texto · **Salida:** Audio

## Inicio rápido

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Los fragmentos de Python y TypeScript usan los SDK de Comfy (`pip install comfy-sdk` y `npm install @comfyorg/sdk`); el fragmento de cURL es la misma llamada mediante HTTP directo. **ID del modelo:** `vertexai/gemini-3.8-flash-lite-tts` **Endpoint:** `POST https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts`

  * Esperar el resultado

  * Encolar y recoger más tarde




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Lee COMFY_API_KEY del entorno.
    # El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    with Comfy() as client:
        result = client.models.run(
            "vertexai/gemini-3.8-flash-lite-tts",
            {
                "contents": [
                    {
                        "parts": [
                            {
                                "text": "Welcome to Comfy. Your render is ready.",
                            },
                        ],
                        "role": "user",
                    },
                ],
                "generationConfig": {
                    "responseModalities": ["AUDIO"],
                    "speechConfig": {
                        "voiceConfig": {
                            "voice": "Kore",
                        },
                    },
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // El SDK crea automáticamente una clave de idempotencia y la reutiliza para los reintentos automáticos.
    const { data } = await comfy.models.run("vertexai/gemini-3.8-flash-lite-tts", {
      contents: [
        {
          parts: [
            {
              text: "Welcome to Comfy. Your render is ready.",
            },
          ],
          role: "user",
        },
      ],
      generationConfig: {
        responseModalities: ["AUDIO"],
        speechConfig: {
          voiceConfig: {
            voice: "Kore",
          },
        },
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Welcome to Comfy. Your render is ready.\"}],\"role\":\"user\"}], \"generationConfig\": {\"responseModalities\":[\"AUDIO\"],\"speechConfig\":{\"voiceConfig\":{\"voice\":\"Kore\"}}}}"
    

El mismo cuerpo, enviado a `POST https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests`. Router responde `201` con un `request_id` en cuanto se admite la ejecución, y el resultado se recoge cuando está listo, desde este proceso o desde otro. [Entrega en cola](https://docs.comfy.org/es/development/comfy-router/queue) recorre el estado, la cancelación y la recogida.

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
                "vertexai/gemini-3.8-flash-lite-tts",
                {
                    "contents": [
                        {
                            "parts": [
                                {
                                    "text": "Welcome to Comfy. Your render is ready.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                    "generationConfig": {
                        "responseModalities": ["AUDIO"],
                        "speechConfig": {
                            "voiceConfig": {
                                "voice": "Kore",
                            },
                        },
                    },
                },
            )
            print("request_id:", handle.request_id)  # con el ID del modelo, todo lo que otro proceso necesita
    
            # Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # La carga propia del proveedor, el mismo valor que devuelve models.run().
            # Una solicitud que falló o se canceló lanza aquí el error tipado de Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Lee COMFY_API_KEY del entorno.
    // Cada llamada a submit() genera su propia Idempotency-Key y la reutiliza en los reintentos automáticos.
    const handle = await comfy.models.submit("vertexai/gemini-3.8-flash-lite-tts", {
      contents: [
        {
          parts: [
            {
              text: "Welcome to Comfy. Your render is ready.",
            },
          ],
          role: "user",
        },
      ],
      generationConfig: {
        responseModalities: ["AUDIO"],
        speechConfig: {
          voiceConfig: {
            voice: "Kore",
          },
        },
      },
    });
    console.log("requestId:", handle.requestId); // con el ID del modelo, todo lo que otro proceso necesita
    
    // Consulta hasta que la solicitud se complete, esperando el Retry-After que indica el servidor.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // El mismo resultado que devuelve models.run(). Una solicitud que falló o se canceló se rechaza aquí.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Envía. Router responde 201 con request_id, status_url, response_url y cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Welcome to Comfy. Your render is ready.\"}],\"role\":\"user\"}], \"generationConfig\": {\"responseModalities\":[\"AUDIO\"],\"speechConfig\":{\"voiceConfig\":{\"voice\":\"Kore\"}}}}"
    
    # 2. Consulta hasta que el estado sea COMPLETED, esperando los segundos de Retry-After que indica cada respuesta.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Recoge. 200 con la salida nativa del modelo, 202 con el cuerpo de estado mientras aún se ejecuta.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Esquema

### Entrada

contents

object[]

requerido

El contenido de la conversación actual con el modelo. Para consultas de un solo turno, esta es una sola instancia. Para consultas de varios turnos, este es un campo repetido que contiene el historial de la conversación y la solicitud más reciente.

contents[].parts

object[]

requerido

contents[].parts[].fileData

object

Datos basados en URI.

contents[].parts[].fileData.fileUri

string

URI

contents[].parts[].fileData.mimeType

string

El tipo de medio del archivo especificado en los campos data o fileUri. Los valores aceptables incluyen los siguientes. Para gemini-2.0-flash-lite y gemini-2.0-flash, la duración máxima de un archivo de audio es de 8.4 horas y la duración máxima de un archivo de video (sin audio) es de una hora. Para más información, consulta los requisitos de audio y video de Gemini. Los archivos de texto deben estar codificados en UTF-8. El contenido del archivo de texto cuenta para el límite de tokens. No hay límite en la resolución de las imágenes.Valores posibles: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Datos en línea en bytes sin procesar. Para gemini-2.0-flash-lite y gemini-2.0-flash, puedes especificar hasta 3000 imágenes usando inlineData.

contents[].parts[].inlineData.data

string (byte)

La codificación base64 de la imagen, PDF o video que se incluye en línea en el prompt. Cuando incluyes medios en línea, también debes especificar el tipo de medio (mimeType) de los datos. Límite de tamaño: 20MBFormato: `byte`

contents[].parts[].inlineData.mimeType

string

El tipo de medio del archivo especificado en los campos data o fileUri. Los valores aceptables incluyen los siguientes. Para gemini-2.0-flash-lite y gemini-2.0-flash, la duración máxima de un archivo de audio es de 8.4 horas y la duración máxima de un archivo de video (sin audio) es de una hora. Para más información, consulta los requisitos de audio y video de Gemini. Los archivos de texto deben estar codificados en UTF-8. El contenido del archivo de texto cuenta para el límite de tokens. No hay límite en la resolución de las imágenes.Valores posibles: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Cómo lee el modelo el video de esta parte. Establece “AGENTIC” para que el modelo decida qué segmentos inspeccionar, en lugar del muestreo de fotogramas a tasa fija. Omite este campo para usar el muestreo a tasa fija predeterminado. Compatible con gemini-3.7-flash y modelos Flash más recientes.

contents[].parts[].speechMetadata

object

Configuraciones por turno para los modelos de texto a voz. speaker nombra el hablante configurado que lee esta parte en una solicitud con varios hablantes. style describe la forma de hablar, por ejemplo “cheerful”. Ambos cuentan como tokens de entrada.

contents[].parts[].speechMetadata.speaker

string

contents[].parts[].speechMetadata.style

string

contents[].parts[].text

string

Un prompt de texto o un fragmento de código.

contents[].parts[].thought

boolean

Indica que esta parte es un paso de pensamiento o razonamiento del modelo.

contents[].role

string

Valores posibles: `user`, `model`

generationConfig

object

Configuraciones de muestreo, longitud y salida para la generación. Todos los campos son opcionales: los campos a continuación que declaran un `default` lo aplican cuando se omiten, y el resto recurre al comportamiento propio del modelo.

generationConfig.imageConfig

object

Configuración para la generación de imágenes

generationConfig.imageConfig.aspectRatio

string

Relación de aspecto de las imágenes generadas

generationConfig.imageConfig.imageOutputOptions

object

Opcional. El formato de salida de las imágenes generadas.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Opcional. La calidad de compresión de la imagen de salida.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Opcional. El formato de imagen con el que se debe guardar la salida, en las rutas de Vertex AI: solicitudes atendidas por las credenciales propias de Comfy, y solicitudes BYOK autenticadas con una cuenta de servicio de GCP. Los valores aceptados allí son `image/png` y `image/jpeg`, que se comparan sin distinguir mayúsculas y se normalizan a minúsculas antes de reenviar la solicitud; cualquier otro valor se rechaza con un 400 que nombra este campo. El valor predeterminado es `image/png` cuando se omite. Una solicitud BYOK autenticada con una clave API de Google AI Studio es la excepción: ese upstream no tiene tal propiedad y rechaza toda la llamada si está presente, así que el campo se elimina de la solicitud en lugar de respetarse o rechazarse, y el formato de salida es el que elija AI Studio. En todas las rutas, lee el tipo de medio de vuelta desde la parte de la respuesta que recibes (`inlineData.mimeType`, o `fileData.mimeType` cuando `uploadImagesToStorage` está establecido) en lugar de asumir el valor que enviaste.

generationConfig.imageConfig.imageSize

string

Opcional. Especifica el tamaño de las imágenes generadas. Los valores admitidos son 1K, 2K, 4K. Si no se especifica, el modelo usará el valor predeterminado 1K.

generationConfig.maxOutputTokens

integer

Número máximo de tokens que se pueden generar en la respuesta. Un token equivale aproximadamente a 4 caracteres. 100 tokens corresponden a unas 60-80 palabras.Alcance: `16` a `65536`

generationConfig.responseFormat

object[]

El formato de audio de salida de los modelos de texto a voz. Establece audio.mimeType en AUDIO_WAV, AUDIO_L16, AUDIO_MULAW o AUDIO_ALAW. Si se omite, el audio es AUDIO_WAV.

generationConfig.responseFormat[].audio

object

generationConfig.responseFormat[].audio.mimeType

string

Uno de AUDIO_WAV, AUDIO_L16, AUDIO_MULAW o AUDIO_ALAW.

generationConfig.responseModalities

`TEXT`, `IMAGE`, `AUDIO`[]

generationConfig.seed

integer

Cuando la semilla se fija en un valor específico, el modelo hace su mejor esfuerzo por proporcionar la misma respuesta a solicitudes repetidas. No se garantiza una salida determinista. Además, cambiar el modelo o las configuraciones de los parámetros, como la temperatura, puede provocar variaciones en la respuesta incluso cuando usas el mismo valor de semilla. De forma predeterminada, se usa un valor de semilla aleatorio. Disponible para los siguientes modelos: gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.speechConfig

object

Configuraciones de voz para los modelos de texto a voz (gemini-3.8-flash-tts y gemini-3.8-flash-lite-tts). Establece voiceConfig para un hablante, o multiSpeakerVoiceConfig para dos hablantes.

generationConfig.speechConfig.multiSpeakerVoiceConfig

object

Las voces de una conversación de dos hablantes. El nombre de cada hablante debe coincidir con speechMetadata.speaker de las partes que lee ese hablante.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs

object[]

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].speaker

string

El nombre del hablante, tal como se usa en speechMetadata.speaker.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].voiceConfig

object

La voz de un hablante de texto a voz: un nombre de voz predefinido como Kore o Puck, o un id de Extended Voice Library.

generationConfig.speechConfig.voiceConfig

object

La voz de un hablante de texto a voz: un nombre de voz predefinido como Kore o Puck, o un id de Extended Voice Library.

generationConfig.speechConfig.voiceConfig.voice

string

generationConfig.stopSequences

string[]

generationConfig.temperature

number

predeterminado:"1"

La temperatura se usa para el muestreo durante la generación de la respuesta, que ocurre cuando se aplican topP y topK. La temperatura controla el grado de aleatoriedad en la selección de tokens. Las temperaturas más bajas son buenas para prompts que requieren una respuesta menos abierta o creativa, mientras que las temperaturas más altas pueden dar lugar a resultados más diversos o creativos. Una temperatura de 0 significa que siempre se seleccionan los tokens con mayor probabilidad. En este caso, las respuestas para un prompt dado son en su mayoría deterministas, pero todavía es posible una pequeña variación. Si el modelo devuelve una respuesta demasiado genérica, demasiado corta, o el modelo da una respuesta de reserva, prueba a aumentar la temperaturaAlcance: `0` a `2`Formato: `float`

generationConfig.thinkingConfig

object

Opcional. Configuración para las funciones de pensamiento. El pensamiento es un proceso en el que el modelo descompone una tarea compleja en pasos más pequeños para generar una respuesta de mayor calidad.

generationConfig.thinkingConfig.includeThoughts

boolean

Opcional. Si es verdadero, el modelo incluirá sus pensamientos en la respuesta.

generationConfig.thinkingConfig.thinkingBudget

integer

Opcional. El presupuesto de tokens para el proceso de pensamiento del modelo. El modelo hará su mejor esfuerzo por mantenerse dentro de este presupuesto.

generationConfig.thinkingConfig.thinkingLevel

string

Opcional. El nivel de pensamiento del modelo.Valores posibles: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

predeterminado:"40"

Top-K cambia la forma en que el modelo selecciona los tokens para la salida. Un top-K de 1 significa que el siguiente token seleccionado es el más probable entre todos los tokens del vocabulario del modelo. Un top-K de 3 significa que el siguiente token se selecciona entre los 3 tokens más probables usando la temperatura.Alcance: `1` a `…`

generationConfig.topP

number

predeterminado:"0.95"

Si se especifica, se usa el muestreo de núcleo. Top-P cambia la forma en que el modelo selecciona los tokens para la salida. Los tokens se seleccionan del más (ver top-K) al menos probable hasta que la suma de sus probabilidades sea igual al valor de top-P. Por ejemplo, si los tokens A, B y C tienen una probabilidad de 0.3, 0.2 y 0.1 y el valor de top-P es 0.5, entonces el modelo seleccionará A o B como el siguiente token usando la temperatura y excluirá a C como candidato. Especifica un valor más bajo para respuestas menos aleatorias y un valor más alto para respuestas más aleatorias.Alcance: `0` a `1`Formato: `float`

safetySettings

object[]

Configuraciones por solicitud para bloquear contenido no seguro. Se aplican a GenerateContentResponse.candidates.

safetySettings[].category

string

requerido

Valores posibles: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

safetySettings[].threshold

string

requerido

Valores posibles: `OFF`, `BLOCK_NONE`, `BLOCK_LOW_AND_ABOVE`, `BLOCK_MEDIUM_AND_ABOVE`, `BLOCK_ONLY_HIGH`

systemInstruction

object

Instrucciones para el modelo para orientarlo hacia un mejor rendimiento. Por ejemplo, “Responde de la forma más concisa posible” o “No uses términos técnicos en tu respuesta”. Las cadenas de texto cuentan para el límite de tokens. El campo role de systemInstruction se ignora y no afecta el rendimiento del modelo. Nota: Solo se debe usar texto en las partes y el contenido de cada parte debe estar en un párrafo separado.

systemInstruction.parts

object[]

requerido

Una lista de partes ordenadas que componen un solo mensaje. Diferentes partes pueden tener diferentes tipos MIME IANA. Para conocer los límites de las entradas, como el número máximo de tokens o el número de imágenes, consulta las especificaciones del modelo en la página de modelos de Google.

systemInstruction.parts[].text

string

Un prompt de texto o un fragmento de código.

systemInstruction.role

string

La identidad de la entidad que crea el mensaje. Se admiten los siguientes valores: user: Indica que el mensaje lo envía una persona real, normalmente un mensaje generado por el usuario. model: Indica que el mensaje lo genera el modelo. El valor model se utiliza para insertar mensajes del modelo en la conversación durante conversaciones de varios turnos. Para conversaciones que no son de varios turnos, este campo puede dejarse en blanco o sin definir.Valores posibles: `user`, `model`

tools

object[]

Un fragmento de código que permite al sistema interactuar con sistemas externos para realizar una acción, o un conjunto de acciones, fuera del conocimiento y el alcance del modelo. Consulta Llamada a funciones.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].name

string

requerido

tools[].functionDeclarations[].parameters

object

Esquema JSON para los parámetros de la función

uploadImagesToStorage

boolean

Si es verdadero, las imágenes generadas se subirán al almacenamiento en la nube y se devolverán como URL firmadas en lugar de datos base64 en línea. Las URL caducan después de 24 horas.

videoMetadata

object

Para la entrada de video, el desplazamiento de inicio y fin del video en formato Duration. Por ejemplo, para especificar un clip de 10 segundos que comienza en 1:00, establece “startOffset”: { “seconds”: 60 } y “endOffset”: { “seconds”: 70 }. Los metadatos solo deben especificarse mientras los datos de video se presentan en inlineData o fileData.

videoMetadata.endOffset

object

Representa un desplazamiento de duración para las posiciones de la línea de tiempo del video.

videoMetadata.endOffset.nanos

integer

Fracciones de segundo con signo a resolución de nanosegundos. Los valores de segundos negativos con fracciones aún deben tener valores de nanos no negativos.Rango: `0` a `999999999`

videoMetadata.endOffset.seconds

integer

Segundos con signo del intervalo de tiempo. Debe estar entre -315,576,000,000 y +315,576,000,000 inclusive.Rango: `-315576000000` a `315576000000`

videoMetadata.startOffset

object

Representa un desplazamiento de duración para las posiciones de la línea de tiempo del video.

videoMetadata.startOffset.nanos

integer

Fracciones de segundo con signo a resolución de nanosegundos. Los valores de segundos negativos con fracciones aún deben tener valores de nanos no negativos.Rango: `0` a `999999999`

videoMetadata.startOffset.seconds

integer

Segundos con signo del intervalo de tiempo. Debe estar entre -315,576,000,000 y +315,576,000,000 inclusive.Rango: `-315576000000` a `315576000000`

Generado a partir del esquema que Router sirve en `GET /v2/models/vertexai/gemini-3.8-flash-lite-tts/openapi.json`, el mismo documento contra el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

candidates

object[]

candidates[].citationMetadata

object

candidates[].citationMetadata.citations

object[]

candidates[].citationMetadata.citations[].authors

string[]

candidates[].citationMetadata.citations[].endIndex

integer

candidates[].citationMetadata.citations[].license

string

candidates[].citationMetadata.citations[].publicationDate

string (date)

Formato: `date`

candidates[].citationMetadata.citations[].startIndex

integer

candidates[].citationMetadata.citations[].title

string

candidates[].citationMetadata.citations[].uri

string

candidates[].content

object

El contenido de la conversación actual con el modelo. Para consultas de un solo turno, es una sola instancia. Para consultas de varios turnos, es un campo repetido que contiene el historial de la conversación y la última solicitud.

candidates[].content.parts

object[]

requerido

candidates[].content.parts[].fileData

object

Datos basados en URI.

candidates[].content.parts[].fileData.fileUri

string

URI

candidates[].content.parts[].fileData.mimeType

string

El tipo de medio del archivo especificado en los campos data o fileUri. Los valores aceptables incluyen los siguientes. Para gemini-2.0-flash-lite y gemini-2.0-flash, la duración máxima de un archivo de audio es de 8.4 horas y la duración máxima de un archivo de video (sin audio) es de una hora. Para obtener más información, consulta los requisitos de audio y video de Gemini. Los archivos de texto deben estar codificados en UTF-8. El contenido del archivo de texto cuenta para el límite de tokens. No hay límite en la resolución de imágenes.Valores posibles: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].inlineData

object

Datos en línea en bytes sin procesar. Para gemini-2.0-flash-lite y gemini-2.0-flash, puedes especificar hasta 3000 imágenes usando inlineData.

candidates[].content.parts[].inlineData.data

string (byte)

La codificación base64 de la imagen, PDF o video que se incluye en línea en el prompt. Cuando incluyes medios en línea, también debes especificar el tipo de medio (mimeType) de los datos. Límite de tamaño: 20MBFormato: `byte`

candidates[].content.parts[].inlineData.mimeType

string

El tipo de medio del archivo especificado en los campos data o fileUri. Los valores aceptables incluyen los siguientes. Para gemini-2.0-flash-lite y gemini-2.0-flash, la duración máxima de un archivo de audio es de 8.4 horas y la duración máxima de un archivo de video (sin audio) es de una hora. Para obtener más información, consulta los requisitos de audio y video de Gemini. Los archivos de texto deben estar codificados en UTF-8. El contenido del archivo de texto cuenta para el límite de tokens. No hay límite en la resolución de imágenes.Valores posibles: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Cómo lee el modelo el video de esta parte. Establece “AGENTIC” para que el modelo decida qué segmentos inspeccionar, en lugar del muestreo de fotogramas a tasa fija. Omítelo para usar el muestreo a tasa fija predeterminado. Compatible con gemini-3.7-flash y modelos Flash más recientes.

candidates[].content.parts[].speechMetadata

object

Configuraciones por turno para los modelos de texto a voz. speaker nombra al hablante configurado que lee esta parte en una solicitud de varios hablantes. style describe la locución, por ejemplo “cheerful”. Ambos cuentan como tokens de entrada.

candidates[].content.parts[].speechMetadata.speaker

string

candidates[].content.parts[].speechMetadata.style

string

candidates[].content.parts[].text

string

Un prompt de texto o un fragmento de código.

candidates[].content.parts[].thought

boolean

Indica que esta parte es un paso de pensamiento o razonamiento del modelo.

candidates[].content.role

string

Valores posibles: `user`, `model`

candidates[].finishReason

string

candidates[].safetyRatings

object[]

candidates[].safetyRatings[].category

string

Valores posibles: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

candidates[].safetyRatings[].probability

string

La probabilidad de que el contenido infrinja la categoría de seguridad especificadaValores posibles: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

createTime

string

Marca de tiempo de cuándo se creó la respuesta.

modelVersion

string

La versión del modelo que se usó para generar la respuesta.

promptFeedback

object

promptFeedback.blockReason

string

promptFeedback.blockReasonMessage

string

promptFeedback.safetyRatings

object[]

promptFeedback.safetyRatings[].category

string

Valores posibles: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

promptFeedback.safetyRatings[].probability

string

La probabilidad de que el contenido infrinja la categoría de seguridad especificada.Valores posibles: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

responseId

string

Identificador único de la respuesta.

usageMetadata

object

usageMetadata.cachedContentTokenCount

integer

Solo salida. Número de tokens en la parte almacenada en caché de la entrada (el contenido en caché).

usageMetadata.candidatesTokenCount

integer

Número de tokens en la o las respuestas.

usageMetadata.candidatesTokensDetails

object[]

Desglose de los tokens de candidatos por modalidad.

usageMetadata.candidatesTokensDetails[].modality

string

Tipo de modalidad del contenido de entrada o de salida.Valores posibles: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.candidatesTokensDetails[].tokenCount

integer

Número de tokens para la modalidad indicada.

usageMetadata.promptTokenCount

integer

Número de tokens en la solicitud. Cuando se establece cachedContent, este sigue siendo el tamaño total efectivo del prompt, es decir, incluye el número de tokens del contenido en caché.

usageMetadata.promptTokensDetails

object[]

Desglose de los tokens del prompt por modalidad.

usageMetadata.promptTokensDetails[].modality

string

Tipo de modalidad del contenido de entrada o de salida.Valores posibles: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.promptTokensDetails[].tokenCount

integer

Número de tokens para la modalidad indicada.

usageMetadata.thoughtsTokenCount

integer

Número de tokens presentes en la salida de razonamiento.

usageMetadata.toolUsePromptTokenCount

integer

Número de tokens presentes en el o los prompts de uso de herramientas.

usageMetadata.toolUsePromptTokensDetails

object[]

Desglose de los tokens del prompt de uso de herramientas por modalidad.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Tipo de modalidad del contenido de entrada o de salida.Valores posibles: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Número de tokens para la modalidad indicada.

usageMetadata.totalTokenCount

integer

Número total de tokens (prompt + candidatos).

usageMetadata.trafficType

string

Tipo de tráfico usado para la solicitud (por ejemplo, PROVISIONED_THROUGHPUT).

## Ejemplos

### Entrada
    
    
    {
      "contents": [
        {
          "parts": [
            {
              "text": "Welcome to Comfy. Your render is ready."
            }
          ],
          "role": "user"
        }
      ],
      "generationConfig": {
        "responseModalities": [
          "AUDIO"
        ],
        "speechConfig": {
          "voiceConfig": {
            "voice": "Kore"
          }
        }
      }
    }
    

### Salida
    
    
    {
      "candidates": [
        {
          "content": {
            "parts": [
              {
                "inlineData": {
                  "data": "UklGRpToAABXQVZFZm10IBAAAAABAAEAwF0AAIC7AAACABAAZGF0YYDKAAA=",
                  "mimeType": "audio/wav"
                }
              }
            ],
            "role": "model"
          },
          "finishReason": "STOP"
        }
      ],
      "modelVersion": "gemini-3.8-flash-lite-tts",
      "usageMetadata": {
        "candidatesTokenCount": 27,
        "candidatesTokensDetails": [
          {
            "modality": "AUDIO",
            "tokenCount": 27
          }
        ],
        "promptTokenCount": 3,
        "promptTokensDetails": [
          {
            "modality": "TEXT",
            "tokenCount": 3
          }
        ],
        "totalTokenCount": 30
      }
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

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code)

[Gemini 3.7 Flash](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-3-7-flash/code)[Gemini 3.8 Flash TTS](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-3-8-flash-tts/code)
