---
url: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-pro-3/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gemini Nano Banana Pro 3 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:59.010580+00:00
---

# Использовать Gemini Nano Banana Pro 3 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-pro-3/code/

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

# Использовать Gemini Nano Banana Pro 3 с Comfy Router

Копировать страницуКопировать страницу

Вызов vertexai/gemini-nano-banana-pro-3 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `vertexai/gemini-nano-banana-pro-3`, доступной через Comfy Router от Google. **Вход:** текст, изображение · **Выход:** изображение + текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода для Python и TypeScript используют SDK Comfy (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по обычному HTTP. **ID модели:** `vertexai/gemini-nano-banana-pro-3` **Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3`

  * Дождаться результата

  * Очередь и сбор результата позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "vertexai/gemini-nano-banana-pro-3",
            {
                "contents": [
                    {
                        "parts": [
                            {
                                "text": "A lighthouse on a cliff at dusk, watercolor.",
                            },
                        ],
                        "role": "user",
                    },
                ],
                "generationConfig": {
                    "imageConfig": {
                        "aspectRatio": "16:9",
                        "imageSize": "2K",
                    },
                    "responseModalities": ["IMAGE"],
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("vertexai/gemini-nano-banana-pro-3", {
      contents: [
        {
          parts: [
            {
              text: "A lighthouse on a cliff at dusk, watercolor.",
            },
          ],
          role: "user",
        },
      ],
      generationConfig: {
        imageConfig: {
          aspectRatio: "16:9",
          imageSize: "2K",
        },
        responseModalities: ["IMAGE"],
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"A lighthouse on a cliff at dusk, watercolor.\"}],\"role\":\"user\"}], \"generationConfig\": {\"imageConfig\":{\"aspectRatio\":\"16:9\",\"imageSize\":\"2K\"},\"responseModalities\":[\"IMAGE\"]}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-nano-banana-pro-3",
                {
                    "contents": [
                        {
                            "parts": [
                                {
                                    "text": "A lighthouse on a cliff at dusk, watercolor.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                    "generationConfig": {
                        "imageConfig": {
                            "aspectRatio": "16:9",
                            "imageSize": "2K",
                        },
                        "responseModalities": ["IMAGE"],
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("vertexai/gemini-nano-banana-pro-3", {
      contents: [
        {
          parts: [
            {
              text: "A lighthouse on a cliff at dusk, watercolor.",
            },
          ],
          role: "user",
        },
      ],
      generationConfig: {
        imageConfig: {
          aspectRatio: "16:9",
          imageSize: "2K",
        },
        responseModalities: ["IMAGE"],
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"A lighthouse on a cliff at dusk, watercolor.\"}],\"role\":\"user\"}], \"generationConfig\": {\"imageConfig\":{\"aspectRatio\":\"16:9\",\"imageSize\":\"2K\"},\"responseModalities\":[\"IMAGE\"]}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Сбор результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

обязательно

Содержимое текущей беседы с моделью. Для одношаговых запросов это один экземпляр. Для многошаговых запросов это повторяющееся поле, содержащее историю беседы и последний запрос.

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

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8,4 часа, а максимальная длина видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].imageMetadata

object

Как редактирование изображения использует это входное изображение. Это поле документируют только некоторые модели изображений; для остальных оно удаляется, в том числе при использовании ключа Google AI Studio (BYOK).

contents[].parts[].imageMetadata.referenceType

string

`BASE_IMAGE` для изображения, которое нужно отредактировать, или `MASK` для маски редактирования, где белый цвет обозначает область для изменения. Google проверяет значение.

contents[].parts[].inlineData

object

Встроенные данные в виде сырых байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

contents[].parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для встраивания непосредственно в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

contents[].parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8,4 часа, а максимальная длина видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Как модель читает видео в этой части. Установите “AGENTIC”, чтобы модель сама решала, какие сегменты просматривать, вместо покадровой выборки с фиксированной частотой. Не указывайте поле, чтобы использовать выборку по умолчанию с фиксированной частотой. Поддерживается в gemini-3.7-flash и более новых моделях Flash.

contents[].parts[].mediaResolution

object

Детализация, с которой модель читает изображение в этой части. Более высокий уровень расходует больше входных токенов. Этот параметр имеет приоритет над `generationConfig.mediaResolution` для данной части.

contents[].parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` или `MEDIA_RESOLUTION_ULTRA_HIGH`. Google проверяет значение.

contents[].parts[].speechMetadata

object

Настройки для каждого хода для моделей синтеза речи. speaker задаёт имя настроенного диктора, который читает эту часть в запросе с несколькими дикторами. style описывает манеру речи, например «cheerful». Оба параметра учитываются как входные токены.

contents[].parts[].speechMetadata.speaker

string

contents[].parts[].speechMetadata.style

string

contents[].parts[].text

string

Текстовый промпт или фрагмент кода.

contents[].parts[].thought

boolean

Указывает, что эта часть является шагом размышления (thinking/reasoning) модели.

contents[].parts[].thoughtSignature

string

Непрозрачная подпись, которую модель возвращает для части. В многошаговом запросе отправляйте части каждого предыдущего хода модели обратно с неизменёнными подписями. Подпись может занимать несколько мегабайт.

contents[].parts[].toolCall

object

Вызов инструмента, сделанный моделью, возвращается в том виде, в котором его отправляет Google. Задача изображения `SVG_LAYERING` возвращает свой SVG в `toolCall.args.svg_code`.

contents[].parts[].toolResponse

object

Результат более раннего `toolCall`, отправленный обратно в следующем ходе в том виде, как его определяет Google.

contents[].role

string

Возможные значения: `user`, `model`

generationConfig

object

Настройки выборки, длины и вывода для генерации. Все поля необязательны: поля ниже, у которых объявлено значение `default`, применяют его, если не указаны, а остальные используют собственное поведение модели.

generationConfig.imageConfig

object

Конфигурация генерации изображений

generationConfig.imageConfig.aspectRatio

string

Необязательно. Соотношение сторон сгенерированного изображения. Опустите его, чтобы модель выбрала сама. Не требуется, когда `imageSize` задан точным значением `WIDTHxHEIGHT`, которое уже фиксирует форму.Возможные значения: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`

generationConfig.imageConfig.background

string

Необязательно. `TRANSPARENT` запрашивает PNG с альфа-каналом и прозрачным фоном; `OPAQUE` запрашивает сплошной фон; `AUTO` позволяет модели выбрать самой.Возможные значения: `AUTO`, `OPAQUE`, `TRANSPARENT`

generationConfig.imageConfig.imageOutputOptions

object

Необязательно. Формат вывода изображений для сгенерированных изображений.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Необязательно. Качество сжатия выходного изображения.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Необязательно. Формат изображения, в котором нужно сохранить результат, на путях Vertex AI: запросы, обслуживаемые собственными учётными данными Comfy, и BYOK-запросы, аутентифицированные сервисным аккаунтом GCP. Допустимые значения там: `image/png` и `image/jpeg`, они сравниваются без учёта регистра и нормализуются к нижнему регистру перед пересылкой запроса; любое другое значение отклоняется с ошибкой 400, в которой указано это поле. По умолчанию используется `image/png`, если поле опущено. Исключение: BYOK-запрос, аутентифицированный API-ключом Google AI Studio. У этого апстрима нет такого свойства, и он отклоняет весь вызов, если оно присутствует, поэтому поле удаляется из запроса, а не соблюдается или отклоняется, а формат вывода будет таким, какой выберет AI Studio. На любом пути считывайте тип медиа из полученной части ответа (`inlineData.mimeType` или `fileData.mimeType`, когда задан `uploadImagesToStorage`), а не полагайтесь на отправленное значение.

generationConfig.imageConfig.imageSize

`1K`, `2K`, `4K`, `8K` | string

Необязательно. Размер сгенерированного изображения: один из именованных размеров `1K`, `2K`, `4K` или `8K` либо точный размер, записанный как `WIDTHxHEIGHT` в пикселях, например `1536x1024`. Точный размер может быть не более 2048x2048 пикселей по общей площади и не более 8:1 по любой из ориентаций; эти два ограничения проверяет Vertex AI, а не эта схема.

generationConfig.imageConfig.task

string

Необязательно. Запрашивает задачу с изображением вместо обычной генерации: `SVG_LAYERING` возвращает редактируемый слоистый SVG в части `toolCall` (`toolCall.args.svg_code`), а `UPSCALE` увеличивает входное изображение.

generationConfig.maxOutputTokens

integer

Максимальное число токенов, которые могут быть сгенерированы в ответе. Токен это примерно 4 символа. 100 токенов соответствуют примерно 60-80 словам.Диапазон: от `16` до `65536`

generationConfig.mediaResolution

string

Необязательно. Детализация по умолчанию, с которой модель читает входные изображения: `MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM` или `MEDIA_RESOLUTION_HIGH`. Более высокий уровень использует больше входных токенов. Собственный `mediaResolution` части имеет приоритет над ним. Google проверяет значение.

generationConfig.responseFormat

object[]

Формат выходного аудио у моделей синтеза речи. Задайте для audio.mimeType значение AUDIO_WAV, AUDIO_L16, AUDIO_MULAW или AUDIO_ALAW. Если поле опущено, аудио имеет формат AUDIO_WAV.

generationConfig.responseFormat[].audio

object

generationConfig.responseFormat[].audio.mimeType

string

Одно из значений AUDIO_WAV, AUDIO_L16, AUDIO_MULAW или AUDIO_ALAW.

generationConfig.responseModalities

`TEXT`, `IMAGE`, `AUDIO`[]

generationConfig.seed

integer

Когда seed зафиксирован на конкретном значении, модель прилагает максимум усилий, чтобы дать одинаковый ответ на повторные запросы. Детерминированный вывод не гарантируется. Кроме того, изменение модели или настроек параметров, например температуры, может вызвать вариации в ответе даже при одном и том же значении seed. По умолчанию используется случайное значение seed. Доступно для следующих моделей:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.speechConfig

object

Настройки голоса для моделей синтеза речи (gemini-3.8-flash-tts и gemini-3.8-flash-lite-tts). Задайте voiceConfig для одного говорящего или multiSpeakerVoiceConfig для двух говорящих.

generationConfig.speechConfig.multiSpeakerVoiceConfig

object

Голоса диалога двух говорящих. Имя каждого говорящего должно совпадать с speechMetadata.speaker у частей, которые читает этот говорящий.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs

object[]

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].speaker

string

Имя говорящего, как оно используется в speechMetadata.speaker.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].voiceConfig

object

Голос говорящего в синтезе речи: название готового голоса, например Kore или Puck, или идентификатор из Extended Voice Library.

generationConfig.speechConfig.voiceConfig

object

Голос говорящего в синтезе речи: название готового голоса, например Kore или Puck, или идентификатор из Extended Voice Library.

generationConfig.speechConfig.voiceConfig.voice

string

generationConfig.stopSequences

string[]

generationConfig.temperature

number

по умолчанию:"1"

Температура используется для выборки во время генерации ответа, которая происходит при применении topP и topK. Температура управляет степенью случайности при выборе токенов. Низкие значения температуры подходят для промптов, требующих менее открытого или творческого ответа, а высокие значения могут давать более разнообразные или творческие результаты. Температура 0 означает, что всегда выбираются токены с наибольшей вероятностью. В этом случае ответы на заданный промпт в основном детерминированы, но небольшая вариативность всё же возможна. Если модель возвращает слишком общий или слишком короткий ответ либо выдаёт запасной ответ, попробуйте увеличить температуру.Диапазон: `0` до `2`Формат: `float`

generationConfig.thinkingConfig

object

Необязательно. Настройки для функций размышления. Размышление это процесс, в котором модель разбивает сложную задачу на меньшие шаги, чтобы сгенерировать ответ более высокого качества.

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

Top-K меняет то, как модель выбирает токены для вывода. Top-K равный 1 означает, что следующий выбранный токен будет самым вероятным среди всех токенов словаря модели. Top-K равный 3 означает, что следующий токен выбирается из 3 самых вероятных токенов с помощью температуры.Диапазон: `1` до `…`

generationConfig.topP

number

по умолчанию:"0.95"

Если указано, используется ядерная выборка (nucleus sampling). Top-P меняет то, как модель выбирает токены для вывода. Токены выбираются от самых вероятных (см. top-K) к наименее вероятным, пока сумма их вероятностей не достигнет значения top-P. Например, если токены A, B и C имеют вероятности 0.3, 0.2 и 0.1, а значение top-P равно 0.5, то модель выберет следующий токен A или B с помощью температуры, а C исключит из кандидатов. Укажите меньшее значение для менее случайных ответов и большее значение для более случайных ответов.Диапазон: `0` до `1`Формат: `float`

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

Инструкции для модели, которые направляют её к более качественной работе. Например, «Отвечай как можно лаконичнее» или «Не используй технические термины в ответе». Текстовые строки учитываются в лимите токенов. Поле role в systemInstruction игнорируется и не влияет на работу модели. Примечание: в parts следует использовать только текст, а содержимое каждой части должно быть отдельным абзацем.

systemInstruction.parts

object[]

обязательно

Упорядоченный список частей, из которых состоит одно сообщение. Разные части могут иметь разные MIME-типы IANA. Ограничения на входы, например максимальное количество токенов или количество изображений, см. в спецификациях модели на странице моделей Google.

systemInstruction.parts[].text

string

Текстовый промпт или фрагмент кода.

systemInstruction.role

string

Идентичность сущности, создающей сообщение. Поддерживаются следующие значения: user: означает, что сообщение отправлено реальным человеком, обычно это сообщение, созданное пользователем. model: означает, что сообщение сгенерировано моделью. Значение model используется для вставки сообщений модели в диалог во время многоходовых бесед. Для бесед, не являющихся многоходовыми, это поле можно оставить пустым или не задавать.Возможные значения: `user`, `model`

tools

object[]

Фрагмент кода, который позволяет системе взаимодействовать с внешними системами для выполнения действия или набора действий за пределами знаний и области применения модели. См. Function calling.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].name

string

обязательно

tools[].functionDeclarations[].parameters

object

JSON-схема для параметров функции

uploadImagesToStorage

boolean

Если true, сгенерированные изображения будут загружены в облачное хранилище и возвращены как подписанные URL вместо встроенных данных base64. URL истекают через 24 часа.

videoMetadata

object

Для видео на входе начальное и конечное смещение видео в формате Duration. Например, чтобы указать 10-секундный фрагмент, начинающийся с 1:00, укажите “startOffset”: { “seconds”: 60 } и “endOffset”: { “seconds”: 70 }. Метаданные следует указывать только тогда, когда видеоданные передаются в inlineData или fileData.

videoMetadata.endOffset

object

Представляет собой смещение длительности для позиций на временной шкале видео.

videoMetadata.endOffset.nanos

integer

Дробные части секунды со знаком с точностью до наносекунд. Отрицательные значения секунд с дробной частью всё равно должны иметь неотрицательные значения nanos.Диапазон: от `0` до `999999999`

videoMetadata.endOffset.seconds

integer

Секунды интервала времени со знаком. Должны быть от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: от `-315576000000` до `315576000000`

videoMetadata.startOffset

object

Представляет собой смещение длительности для позиций на временной шкале видео.

videoMetadata.startOffset.nanos

integer

Дробные части секунды со знаком с точностью до наносекунд. Отрицательные значения секунд с дробной частью всё равно должны иметь неотрицательные значения nanos.Диапазон: от `0` до `999999999`

videoMetadata.startOffset.seconds

integer

Секунды интервала времени со знаком. Должны быть от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: от `-315576000000` до `315576000000`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/vertexai/gemini-nano-banana-pro-3/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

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

Содержимое текущего диалога с моделью. Для одноходовых запросов это один экземпляр. Для многоходовых запросов это повторяющееся поле, которое содержит историю диалога и последний запрос.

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

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Для получения дополнительных сведений см. требования Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничения на разрешение изображения нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].imageMetadata

object

Как при редактировании изображения используется это входное изображение. Это поле документируют только некоторые модели изображений; для остальных моделей и при использовании ключа BYOK Google AI Studio оно удаляется.

candidates[].content.parts[].imageMetadata.referenceType

string

`BASE_IMAGE` для изображения, которое нужно отредактировать, или `MASK` для маски редактирования, где белым отмечена область, которую нужно изменить. Google проверяет значение.

candidates[].content.parts[].inlineData

object

Встроенные данные в виде необработанных байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

candidates[].content.parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для встраивания в промпт. При встраивании медиа в промпт необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Для получения дополнительных сведений см. требования Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничения на разрешение изображения нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Как модель читает видео в этой части. Установите «AGENTIC», чтобы модель сама решала, какие сегменты проверять, вместо выборки кадров с фиксированной частотой. Не указывайте параметр, чтобы использовать выборку кадров с фиксированной частотой по умолчанию. Поддерживается в gemini-3.7-flash и более новых моделях Flash.

candidates[].content.parts[].mediaResolution

object

Детализация, с которой модель читает изображение в этой части. Более высокий уровень использует больше входных токенов. Этот параметр имеет приоритет над `generationConfig.mediaResolution` для этой части.

candidates[].content.parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` или `MEDIA_RESOLUTION_ULTRA_HIGH`. Google проверяет значение.

candidates[].content.parts[].speechMetadata

object

Настройки для каждого хода для моделей синтеза речи. speaker задает настроенного диктора, который читает эту часть в запросе с несколькими дикторами. style описывает подачу, например «cheerful». Оба параметра учитываются как входные токены.

candidates[].content.parts[].speechMetadata.speaker

string

candidates[].content.parts[].speechMetadata.style

string

candidates[].content.parts[].text

string

Текстовый промпт или фрагмент кода.

candidates[].content.parts[].thought

boolean

Указывает, что эта часть представляет собой шаг размышления (thinking/reasoning) модели.

candidates[].content.parts[].thoughtSignature

string

Непрозрачная подпись, которую модель возвращает для части. В многошаговом запросе отправляйте части каждого предыдущего хода модели обратно с неизменёнными подписями. Подпись может занимать несколько мегабайт.

candidates[].content.parts[].toolCall

object

Вызов инструмента, сделанный моделью, возвращается в том виде, в каком его отправляет Google. Задача изображения `SVG_LAYERING` возвращает свой SVG в `toolCall.args.svg_code`.

candidates[].content.parts[].toolResponse

object

Результат более раннего `toolCall`, отправленный обратно в следующем ходе в том виде, как его определяет Google.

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

Временная метка создания ответа.

modelVersion

string

Версия модели, использованная для генерации ответа.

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

Только вывод. Количество токенов в кэшированной части входа (кэшированное содержимое).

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

Количество токенов в выводе размышлений.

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
              "text": "A lighthouse on a cliff at dusk, watercolor."
            }
          ],
          "role": "user"
        }
      ],
      "generationConfig": {
        "imageConfig": {
          "aspectRatio": "16:9",
          "imageSize": "2K"
        },
        "responseModalities": [
          "IMAGE"
        ]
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
                  "data": "PGJhc2U2ND4=",
                  "mimeType": "image/png"
                }
              }
            ],
            "role": "model"
          },
          "finishReason": "STOP"
        }
      ],
      "modelVersion": "gemini-nano-banana-pro-3",
      "responseId": "7c6b5a49-3827-1605-f4e3-d2c1b0a99887",
      "usageMetadata": {
        "candidatesTokenCount": 1290,
        "promptTokenCount": 11,
        "totalTokenCount": 1301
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/google/gemini-nano-banana-pro-3/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/google/gemini-nano-banana-pro-3/code)

[Gemini Nano Banana 2.1](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code)[Google Gemini](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini/code)
