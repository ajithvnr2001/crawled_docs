---
url: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gemini 3.8 Flash Lite TTS \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:36.388159+00:00
---

# Использовать Gemini 3.8 Flash Lite TTS с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Входы
    * Выходы
  * Перед публикацией



Google

# Использовать Gemini 3.8 Flash Lite TTS с Comfy Router

Копировать страницуКопировать страницу

Вызов vertexai/gemini-3.8-flash-lite-tts через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Ссылка на API для `vertexai/gemini-3.8-flash-lite-tts`, предоставляемого Comfy Router от Google. **Вход:** Текст · **Выход:** Аудио

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов напрямую по HTTP. **ID модели:** `vertexai/gemini-3.8-flash-lite-tts` **Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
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
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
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
    

The same body, sent to `POST https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/ru/development/comfy-router/queue) walks through status, cancellation and collection.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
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
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Poll until the request completes, waiting the Retry-After the server names.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # The provider's own payload, the same value models.run() returns.
            # A request that failed or was cancelled raises the typed Router error here.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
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
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, выдерживая Retry-After, который указал сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Welcome to Comfy. Your render is ready.\"}],\"role\":\"user\"}], \"generationConfig\": {\"responseModalities\":[\"AUDIO\"],\"speechConfig\":{\"voiceConfig\":{\"voice\":\"Kore\"}}}}"
    
    # 2. Опрашивайте до статуса COMPLETED, выдерживая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.8-flash-lite-tts/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

обязательно

Содержимое текущего диалога с моделью. Для одноходовых запросов это один экземпляр. Для многоходовых запросов это повторяющееся поле, содержащее историю диалога и последний запрос.

contents[].parts

object[]

обязательно

contents[].parts[].fileData

object

Данные на основе URI.

contents[].parts[].fileData.fileUri

string

URI

contents[].parts[].fileData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8.4 часа, а максимальная длина видеофайла (без аудио) составляет один час. Для получения дополнительной информации см. раздел «Требования Gemini к аудио и видео». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображения нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Встроенные данные в виде сырых байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

contents[].parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео, которые нужно включить в промпт встроенно. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

contents[].parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8.4 часа, а максимальная длина видеофайла (без аудио) составляет один час. Для получения дополнительной информации см. раздел «Требования Gemini к аудио и видео». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображения нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Как модель читает видео из этой части. Установите «AGENTIC», чтобы модель сама решала, какие сегменты просматривать, вместо выборки кадров с фиксированной частотой. Не указывайте поле, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается на gemini-3.7-flash и более новых моделях Flash.

contents[].parts[].speechMetadata

object

Настройки для каждого хода для моделей text-to-speech. speaker задаёт настроенного говорящего, который читает эту часть в запросе с несколькими говорящими. style описывает манеру подачи, например «cheerful». И то, и другое учитывается как входные токены.

contents[].parts[].speechMetadata.speaker

string

contents[].parts[].speechMetadata.style

string

contents[].parts[].text

string

Текстовый промпт или фрагмент кода.

contents[].parts[].thought

boolean

Указывает, что эта часть является шагом размышления/рассуждения модели.

contents[].role

string

Возможные значения: `user`, `model`

generationConfig

object

Настройки выборки, длины и вывода для генерации. Все поля необязательны: поля ниже, у которых объявлен `default`, применяют его, если поле не указано, а остальные используют собственное поведение модели.

generationConfig.imageConfig

object

Конфигурация генерации изображений

generationConfig.imageConfig.aspectRatio

string

Соотношение сторон для сгенерированных изображений

generationConfig.imageConfig.imageOutputOptions

object

Необязательно. Формат вывода изображений для сгенерированных изображений.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Необязательно. Качество сжатия выходного изображения.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Необязательно. Формат изображения, в котором должен сохраняться результат, на путях Vertex AI: запросы, обслуживаемые собственными учётными данными Comfy, и BYOK-запросы, аутентифицированные сервисным аккаунтом GCP. Допустимые значения там: `image/png` и `image/jpeg`; сравнение идёт без учёта регистра, и перед пересылкой запроса значения приводятся к нижнему регистру, а любое другое значение отклоняется с ошибкой 400, в которой указано это поле. Если поле не указано, используется `image/png`. Исключение составляет BYOK-запрос, аутентифицированный API-ключом Google AI Studio: у этого апстрима нет такого свойства, и он отклоняет весь вызов, если оно присутствует, поэтому поле удаляется из запроса, а не учитывается или отклоняется, а формат вывода определяется тем, что выберет AI Studio. На любом пути считывайте тип медиа из полученной части ответа (`inlineData.mimeType` или `fileData.mimeType`, если задан `uploadImagesToStorage`), а не предполагайте значение, которое отправили.

generationConfig.imageConfig.imageSize

string

Необязательно. Задаёт размер сгенерированных изображений. Поддерживаются значения 1K, 2K, 4K. Если не указано, модель использует значение по умолчанию 1K.

generationConfig.maxOutputTokens

integer

Максимальное количество токенов, которые можно сгенерировать в ответе. Один токен примерно равен 4 символам. 100 токенов соответствуют примерно 60-80 словам.Диапазон: от `16` до `65536`

generationConfig.responseFormat

object[]

Формат выходного аудио для моделей синтеза речи. Установите audio.mimeType в AUDIO_WAV, AUDIO_L16, AUDIO_MULAW или AUDIO_ALAW. Если параметр не указан, аудио имеет формат AUDIO_WAV.

generationConfig.responseFormat[].audio

object

generationConfig.responseFormat[].audio.mimeType

string

Одно из значений: AUDIO_WAV, AUDIO_L16, AUDIO_MULAW или AUDIO_ALAW.

generationConfig.responseModalities

`TEXT`, `IMAGE`, `AUDIO`[]

generationConfig.seed

integer

Если seed зафиксирован на определённом значении, модель старается вернуть одинаковый ответ на повторные запросы. Детерминированный вывод не гарантируется. Кроме того, изменение модели или настроек параметров, например температуры, может вызывать различия в ответе даже при использовании одного и того же значения seed. По умолчанию используется случайное значение seed. Доступно для следующих моделей: gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.speechConfig

object

Настройки голоса для моделей синтеза речи (gemini-3.8-flash-tts и gemini-3.8-flash-lite-tts). Установите voiceConfig для одного говорящего или multiSpeakerVoiceConfig для двух говорящих.

generationConfig.speechConfig.multiSpeakerVoiceConfig

object

Голоса для диалога двух говорящих. Имя каждого говорящего должно совпадать со speechMetadata.speaker в частях, которые читает этот говорящий.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs

object[]

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].speaker

string

Имя говорящего, как оно используется в speechMetadata.speaker.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].voiceConfig

object

Голос говорящего в синтезе речи: предустановленное имя голоса, например Kore или Puck, либо идентификатор из Extended Voice Library.

generationConfig.speechConfig.voiceConfig

object

Голос говорящего в синтезе речи: предустановленное имя голоса, например Kore или Puck, либо идентификатор из Extended Voice Library.

generationConfig.speechConfig.voiceConfig.voice

string

generationConfig.stopSequences

string[]

generationConfig.temperature

number

по умолчанию:"1"

Температура используется для выборки при генерации ответа, которая выполняется после применения topP и topK. Температура управляет степенью случайности выбора токенов. Низкие температуры подходят для промптов, где нужен менее свободный или творческий ответ, а высокие температуры могут давать более разнообразные или творческие результаты. Температура 0 означает, что всегда выбираются токены с наибольшей вероятностью. В этом случае ответы на заданный промпт в основном детерминированы, но небольшая вариация всё же возможна. Если модель возвращает слишком общий или слишком короткий ответ либо выдаёт запасной ответ, попробуйте повысить температуру.Диапазон: от `0` до `2`Формат: `float`

generationConfig.thinkingConfig

object

Необязательно. Настройка функций размышления. Размышление это процесс, в котором модель разбивает сложную задачу на меньшие шаги, чтобы сгенерировать более качественный ответ.

generationConfig.thinkingConfig.includeThoughts

boolean

Необязательно. Если true, модель включит свои размышления в ответ.

generationConfig.thinkingConfig.thinkingBudget

integer

Необязательно. Бюджет токенов для процесса размышления модели. Модель постарается не выходить за пределы этого бюджета.

generationConfig.thinkingConfig.thinkingLevel

string

Необязательно. Уровень размышления для модели.Возможные значения: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

по умолчанию:"40"

Top-K меняет то, как модель выбирает токены для вывода. Значение top-K, равное 1, означает, что следующий выбранный токен будет самым вероятным среди всех токенов словаря модели. Значение top-K, равное 3, означает, что следующий токен выбирается из 3 самых вероятных токенов с использованием температуры.Диапазон: от `1` до `…`

generationConfig.topP

number

по умолчанию:"0.95"

Если указано, используется нуклеарная выборка. Top-P меняет то, как модель выбирает токены для вывода. Токены выбираются от самых вероятных (см. top-K) до наименее вероятных, пока сумма их вероятностей не достигнет значения top-P. Например, если токены A, B и C имеют вероятности 0.3, 0.2 и 0.1, а значение top-P равно 0.5, модель выберет A или B в качестве следующего токена с использованием температуры, а C исключит из кандидатов. Укажите меньшее значение для менее случайных ответов и большее для более случайных.Диапазон: от `0` до `1`Формат: `float`

safetySettings

object[]

Настройки блокировки небезопасного содержимого для каждого запроса. Применяются к GenerateContentResponse.candidates.

safetySettings[].category

string

обязательно

Возможные значения: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

safetySettings[].threshold

string

обязательно

Возможные значения: `OFF`, `BLOCK_NONE`, `BLOCK_LOW_AND_ABOVE`, `BLOCK_MEDIUM_AND_ABOVE`, `BLOCK_ONLY_HIGH`

systemInstruction

object

Инструкции для модели, направляющие её к более качественной работе. Например, «Отвечай как можно короче» или «Не используй технические термины в ответе». Текстовые строки учитываются в лимите токенов. Поле role в systemInstruction игнорируется и не влияет на работу модели. Примечание: в parts следует использовать только текст, а содержимое каждой части должно быть отдельным абзацем.

systemInstruction.parts

object[]

обязательно

Упорядоченный список частей, составляющих одно сообщение. Разные части могут иметь разные MIME-типы IANA. Ограничения на входы, например максимальное число токенов или количество изображений, описаны в спецификациях модели на странице моделей Google.

systemInstruction.parts[].text

string

Текстовый промпт или фрагмент кода.

systemInstruction.role

string

Идентификатор сущности, создающей сообщение. Поддерживаются следующие значения: user: сообщение отправлено реальным человеком, обычно это сообщение, созданное пользователем. model: сообщение сгенерировано моделью. Значение model используется для вставки сообщений от модели в диалог в ходе многошаговых бесед. В беседах без нескольких шагов это поле можно оставить пустым или не задавать.Возможные значения: `user`, `model`

tools

object[]

Фрагмент кода, позволяющий системе взаимодействовать с внешними системами для выполнения действия или набора действий за пределами знаний и возможностей модели. См. Function calling.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].name

string

обязательно

tools[].functionDeclarations[].parameters

object

JSON-схема параметров функции

uploadImagesToStorage

boolean

Если задано значение true, сгенерированные изображения загружаются в облачное хранилище и возвращаются как подписанные URL вместо встроенных данных base64. Срок действия URL истекает через 24 часа.

videoMetadata

object

Для видео на входе: смещения начала и конца видео в формате Duration. Например, чтобы указать 10-секундный фрагмент, начинающийся на 1:00, задайте “startOffset”: { “seconds”: 60 } и “endOffset”: { “seconds”: 70 }. Метаданные следует указывать, только если видеоданные передаются в inlineData или fileData.

videoMetadata.endOffset

object

Представляет смещение длительности для позиций на таймлайне видео.

videoMetadata.endOffset.nanos

integer

Дробная часть секунды со знаком в наносекундном разрешении. Отрицательные значения секунд с дробной частью должны иметь неотрицательные значения nanos.Диапазон: `0` до `999999999`

videoMetadata.endOffset.seconds

integer

Целые секунды со знаком в пределах интервала времени. Должно быть от -315 576 000 000 до +315 576 000 000 включительно.Диапазон: `-315576000000` до `315576000000`

videoMetadata.startOffset

object

Представляет смещение длительности для позиций на таймлайне видео.

videoMetadata.startOffset.nanos

integer

Дробная часть секунды со знаком в наносекундном разрешении. Отрицательные значения секунд с дробной частью должны иметь неотрицательные значения nanos.Диапазон: `0` до `999999999`

videoMetadata.startOffset.seconds

integer

Целые секунды со знаком в пределах интервала времени. Должно быть от -315 576 000 000 до +315 576 000 000 включительно.Диапазон: `-315576000000` до `315576000000`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/vertexai/gemini-3.8-flash-lite-tts/openapi.json`; это тот же документ, по которому проверяется вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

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

Формат: `date`

candidates[].citationMetadata.citations[].startIndex

integer

candidates[].citationMetadata.citations[].title

string

candidates[].citationMetadata.citations[].uri

string

candidates[].content

object

Содержимое текущего диалога с моделью. Для одноходовых запросов это единственный экземпляр. Для многоходовых запросов это повторяющееся поле, которое содержит историю диалога и последний запрос.

candidates[].content.parts

object[]

обязательно

candidates[].content.parts[].fileData

object

Данные на основе URI.

candidates[].content.parts[].fileData.fileUri

string

URI

candidates[].content.parts[].fileData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].inlineData

object

Встроенные данные в виде необработанных байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

candidates[].content.parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для встраивания в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Как модель читает видео в этой части. Установите «AGENTIC», чтобы модель сама решала, какие сегменты просматривать, вместо выборки кадров с фиксированной частотой. Не указывайте значение, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается в gemini-3.7-flash и более новых моделях Flash.

candidates[].content.parts[].speechMetadata

object

Настройки для каждого хода в моделях text-to-speech. speaker задаёт настроенного диктора, который читает эту часть в запросе с несколькими дикторами. style описывает манеру подачи, например «cheerful». Оба параметра учитываются как входные токены.

candidates[].content.parts[].speechMetadata.speaker

string

candidates[].content.parts[].speechMetadata.style

string

candidates[].content.parts[].text

string

Текстовый промпт или фрагмент кода.

candidates[].content.parts[].thought

boolean

Указывает, что эта часть является шагом размышления модели.

candidates[].content.role

string

Возможные значения: `user`, `model`

candidates[].finishReason

string

candidates[].safetyRatings

object[]

candidates[].safetyRatings[].category

string

Возможные значения: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

candidates[].safetyRatings[].probability

string

Вероятность того, что содержимое нарушает указанную категорию безопасностиВозможные значения: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

createTime

string

Метка времени создания ответа.

modelVersion

string

Версия модели, использованной для генерации ответа.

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

Возможные значения: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

promptFeedback.safetyRatings[].probability

string

Вероятность того, что содержимое нарушает указанную категорию безопасностиВозможные значения: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

responseId

string

Уникальный идентификатор ответа.

usageMetadata

object

usageMetadata.cachedContentTokenCount

integer

Только для вывода. Количество токенов в кэшированной части входных данных (кэшированное содержимое).

usageMetadata.candidatesTokenCount

integer

Количество токенов в ответе (ответах).

usageMetadata.candidatesTokensDetails

object[]

Разбивка токенов кандидатов по модальностям.

usageMetadata.candidatesTokensDetails[].modality

string

Тип модальности входного или выходного содержимого.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.candidatesTokensDetails[].tokenCount

integer

Количество токенов для указанной модальности.

usageMetadata.promptTokenCount

integer

Количество токенов в запросе. Если задан cachedContent, это по-прежнему общий эффективный размер промпта, то есть он включает количество токенов в кэшированном содержимом.

usageMetadata.promptTokensDetails

object[]

Разбивка токенов промпта по модальностям.

usageMetadata.promptTokensDetails[].modality

string

Тип модальности входного или выходного содержимого.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.promptTokensDetails[].tokenCount

integer

Количество токенов для указанной модальности.

usageMetadata.thoughtsTokenCount

integer

Количество токенов в выходных данных рассуждений.

usageMetadata.toolUsePromptTokenCount

integer

Количество токенов в промптах использования инструментов.

usageMetadata.toolUsePromptTokensDetails

object[]

Разбивка токенов промптов использования инструментов по модальностям.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Тип модальности входного или выходного содержимого.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Количество токенов для указанной модальности.

usageMetadata.totalTokenCount

integer

Общее количество токенов (промпт + кандидаты).

usageMetadata.trafficType

string

Тип трафика, использованный для запроса (например, PROVISIONED_THROUGHPUT).

## Примеры

### Входы
    
    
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
    

### Выходы
    
    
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
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code)

[Gemini 3.7 Flash](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-3-7-flash/code)[Gemini 3.8 Flash TTS](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-3-8-flash-tts/code)
