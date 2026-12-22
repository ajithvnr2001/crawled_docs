---
url: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-helium/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gemini Helium \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:51:55.603774+00:00
---

# Использовать Gemini Helium с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-helium/code/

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

# Использовать Gemini Helium с Comfy Router

Копировать страницуКопировать страницу

Вызов vertexai/gemini-helium через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `vertexai/gemini-helium`, предоставляемой Comfy Router от Google. **Вход:** Текст, Изображение, Аудио, Видео · **Выход:** Текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `vertexai/gemini-helium` **Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-helium`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "vertexai/gemini-helium",
            {
                "contents": [
                    {
                        "parts": [
                            {
                                "text": "Describe a robot learning to paint, in two sentences.",
                            },
                        ],
                        "role": "user",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("vertexai/gemini-helium", {
      contents: [
        {
          parts: [
            {
              text: "Describe a robot learning to paint, in two sentences.",
            },
          ],
          role: "user",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-helium \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Describe a robot learning to paint, in two sentences.\"}],\"role\":\"user\"}]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/vertexai/gemini-helium/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-helium",
                {
                    "contents": [
                        {
                            "parts": [
                                {
                                    "text": "Describe a robot learning to paint, in two sentences.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("vertexai/gemini-helium", {
      contents: [
        {
          parts: [
            {
              text: "Describe a robot learning to paint, in two sentences.",
            },
          ],
          role: "user",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-helium/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Describe a robot learning to paint, in two sentences.\"}],\"role\":\"user\"}]}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-helium/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-helium/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

обязательно

Содержимое текущего диалога с моделью. Для одноходовых запросов это один экземпляр. Для многоходовых запросов это повторяющееся поле, которое содержит историю диалога и последний запрос.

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

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения включают следующее. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) — один час. Дополнительные сведения см. в разделе «Требования Gemini к аудио и видео». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. На разрешение изображения ограничений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].imageMetadata

object

Как редактирование изображения использует это входное изображение. Это поле документируют только некоторые модели изображений; для остальных моделей, а также при использовании ключа BYOK Google AI Studio оно удаляется.

contents[].parts[].imageMetadata.referenceType

string

`BASE_IMAGE` для изображения, которое нужно отредактировать, или `MASK` для маски редактирования, где белый цвет отмечает область, которую нужно изменить. Google проверяет значение.

contents[].parts[].inlineData

object

Встроенные данные в необработанных байтах. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

contents[].parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для включения непосредственно в промпт. При включении медиа непосредственно в промпт также необходимо указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

contents[].parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения включают следующее. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) — один час. Дополнительные сведения см. в разделе «Требования Gemini к аудио и видео». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. На разрешение изображения ограничений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Как модель читает видео этой части. Установите «AGENTIC», чтобы модель сама решала, какие сегменты просматривать, вместо выборки кадров с фиксированной частотой. Не указывайте этот параметр, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается на gemini-3.7-flash и более новых моделях Flash.

contents[].parts[].mediaResolution

object

Уровень детализации, с которым модель считывает изображение этой части. Более высокий уровень использует больше входных токенов. Этот параметр имеет приоритет над `generationConfig.mediaResolution` для этой части.

contents[].parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` или `MEDIA_RESOLUTION_ULTRA_HIGH`. Google проверяет это значение.

contents[].parts[].speechMetadata

object

Настройки для каждого отдельного фрагмента (per-turn) в моделях текст-в-речь. `speaker` задаёт настроенного диктора, который читает эту часть в запросе с несколькими дикторами. `style` описывает манеру подачи, например «cheerful». Оба поля считаются входными токенами.

contents[].parts[].speechMetadata.speaker

string

contents[].parts[].speechMetadata.style

string

contents[].parts[].text

string

Текстовый промпт или фрагмент кода.

contents[].parts[].thought

boolean

Указывает, что эта часть является шагом рассуждения (thinking) модели.

contents[].parts[].thoughtSignature

string

Непрозрачная подпись, которую модель возвращает для части. В многоходовом запросе отправляйте части каждого предыдущего хода модели обратно с неизменёнными подписями. Подпись может занимать несколько мегабайт.

contents[].parts[].toolCall

object

Вызов инструмента, сделанный моделью, возвращается в том виде, в каком его отправляет Google. Задача изображения `SVG_LAYERING` возвращает свой SVG в `toolCall.args.svg_code`.

contents[].parts[].toolResponse

object

Результат более раннего `toolCall`, отправленный обратно позже, в следующем ходе, в соответствии с определением Google.

contents[].role

string

Возможные значения: `user`, `model`

generationConfig

object

Настройки выборки, длины и вывода для генерации. Все поля необязательны: поля ниже, в которых указан `default`, применяют его, если поле не указано, а остальные используют собственное поведение модели.

generationConfig.imageConfig

object

Настройка генерации изображений

generationConfig.imageConfig.aspectRatio

string

Соотношение сторон для сгенерированных изображений

generationConfig.imageConfig.background

string

Необязательно. `TRANSPARENT` запрашивает PNG с альфа-каналом и прозрачным фоном. Только некоторые модели изображений описывают это поле.

generationConfig.imageConfig.imageOutputOptions

object

Необязательно. Формат выходного изображения для сгенерированных изображений.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Необязательно. Качество сжатия выходного изображения.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Необязательно. Формат изображения, в котором должен быть сохранён результат на путях Vertex AI: запросы, обслуживаемые собственными учётными данными Comfy, и запросы BYOK, аутентифицированные с помощью сервисного аккаунта GCP. Там допустимы значения `image/png` и `image/jpeg`; они сравниваются без учёта регистра и приводятся к нижнему регистру до передачи запроса, а любое другое значение отклоняется с ошибкой 400, в которой указано это поле. Если параметр опущен, по умолчанию используется `image/png`. Исключение — запрос BYOK, аутентифицированный с помощью API-ключа Google AI Studio: у вышестоящего сервиса нет такого свойства, и он отклоняет весь вызов, если свойство присутствует, поэтому поле удаляется из запроса, а не учитывается и не отклоняется, а формат результата определяется тем, что выберет AI Studio. На каждом пути считывайте тип медиа из полученной вами части ответа (`inlineData.mimeType` или `fileData.mimeType`, если задан `uploadImagesToStorage`), а не исходите из предположения, что отправленное значение сохранится.

generationConfig.imageConfig.imageSize

string

Необязательно. Задаёт размер сгенерированных изображений. Поддерживаемые значения: 1K, 2K, 4K. Если не указано, модель использует значение по умолчанию 1K. Некоторые модели также принимают точный размер, записанный как `WIDTHxHEIGHT` в пикселях, например `1536x1024`, а некоторые по умолчанию используют 2K.

generationConfig.imageConfig.task

string

Необязательно. Запрашивает задачу обработки изображения вместо обычной генерации: `SVG_LAYERING` возвращает редактируемый многослойный SVG в части `toolCall` (`toolCall.args.svg_code`), а `UPSCALE` масштабирует входное изображение. Только некоторые модели изображений документируют это поле.

generationConfig.maxOutputTokens

integer

Максимальное количество токенов, которое может быть сгенерировано в ответе. Один токен примерно равен 4 символам. 100 токенов соответствуют примерно 60-80 словам.Диапазон: `16`–`65536`

generationConfig.mediaResolution

string

Необязательно. Уровень детализации по умолчанию, с которым модель читает входные изображения: `MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM` или `MEDIA_RESOLUTION_HIGH`. Более высокий уровень использует больше входных токенов. Собственное значение `mediaResolution` для части имеет приоритет над этим параметром. Google проверяет это значение.

generationConfig.responseFormat

object[]

Формат выходного аудио моделей синтеза речи. Установите audio.mimeType в AUDIO_WAV, AUDIO_L16, AUDIO_MULAW или AUDIO_ALAW. Если параметр не указан, аудио имеет формат AUDIO_WAV.

generationConfig.responseFormat[].audio

object

generationConfig.responseFormat[].audio.mimeType

string

Одно из значений: AUDIO_WAV, AUDIO_L16, AUDIO_MULAW или AUDIO_ALAW.

generationConfig.responseModalities

`TEXT`, `IMAGE`, `AUDIO`[]

generationConfig.seed

integer

Когда seed зафиксирован на определённом значении, модель прилагает максимум усилий, чтобы при повторных запросах вернуть тот же ответ. Детерминированный вывод не гарантируется. Кроме того, изменение модели или настроек параметров, например температуры, может приводить к различиям в ответе даже при использовании одного и того же значения seed. По умолчанию используется случайное значение seed. Доступно для следующих моделей:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.speechConfig

object

Настройки голоса для моделей преобразования текста в речь (gemini-3.8-flash-tts и gemini-3.8-flash-lite-tts). Задайте voiceConfig для одного говорящего или multiSpeakerVoiceConfig для двух говорящих.

generationConfig.speechConfig.multiSpeakerVoiceConfig

object

Голоса двух участников диалога. Каждое имя говорящего должно совпадать со значением speechMetadata.speaker в тех частях, которые читает этот говорящий.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs

object[]

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].speaker

string

Имя говорящего, как оно используется в `speechMetadata.speaker`.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].voiceConfig

object

Голос диктора синтеза речи: предустановленное имя голоса, например Kore или Puck, либо идентификатор из Extended Voice Library.

generationConfig.speechConfig.voiceConfig

object

Голос диктора синтеза речи: предустановленное имя голоса, например Kore или Puck, либо идентификатор из Extended Voice Library.

generationConfig.speechConfig.voiceConfig.voice

string

generationConfig.stopSequences

string[]

generationConfig.temperature

number

по умолчанию:"1"

Температура используется для выборки при генерации ответа, которая происходит при применении topP и topK. Температура управляет степенью случайности при выборе токенов. Низкие значения температуры подходят для промптов, требующих менее открытого или творческого ответа, тогда как высокие значения могут приводить к более разнообразным или творческим результатам. Температура 0 означает, что всегда выбираются токены с наибольшей вероятностью. В этом случае ответы на заданный промпт в основном детерминированы, но небольшая вариативность всё ещё возможна. Если модель возвращает слишком общий или слишком короткий ответ либо выдаёт запасной ответ, попробуйте увеличить температуруДиапазон: `0`–`2`Формат: `float`

generationConfig.thinkingConfig

object

Необязательно. Настройки функций мышления. Мышление представляет собой процесс, в ходе которого модель разбивает сложную задачу на более мелкие шаги, чтобы сгенерировать более качественный ответ.

generationConfig.thinkingConfig.includeThoughts

boolean

Необязательно. Если задано true, модель включит в ответ свои рассуждения.

generationConfig.thinkingConfig.thinkingBudget

integer

Необязательно. Бюджет токенов для процесса размышления модели. Модель постарается не выходить за пределы этого бюджета.

generationConfig.thinkingConfig.thinkingLevel

string

Необязательно. Уровень рассуждений для модели.Возможные значения: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

по умолчанию:"40"

Top-K определяет, как модель выбирает токены для вывода. При Top-K = 1 следующий выбранный токен является наиболее вероятным среди всех токенов словаря модели. При Top-K = 3 следующий токен выбирается из 3 наиболее вероятных токенов с помощью temperature.Диапазон: `1`–`…`

generationConfig.topP

number

по умолчанию:"0.95"

Если задано, используется нуклеусная выборка. Top-P изменяет способ выбора моделью токенов для вывода. Токены выбираются от наиболее вероятных (см. top-K) к наименее вероятным, пока сумма их вероятностей не достигнет значения top-P. Например, если токены A, B и C имеют вероятность 0.3, 0.2 и 0.1, а значение top-P равно 0.5, то модель выберет либо A, либо B в качестве следующего токена с использованием температуры и исключит C из числа кандидатов. Укажите меньшее значение для менее случайных ответов и большее значение для более случайных ответов.Диапазон: `0`–`1`Формат: `float`

safetySettings

object[]

Настройки для отдельного запроса по блокировке небезопасного содержимого. Применяются к GenerateContentResponse.candidates.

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

Инструкции для модели, помогающие ей работать лучше. Например, «Отвечайте как можно короче» или «Не используйте технические термины в ответе». Текстовые строки учитываются в лимите токенов. Поле role в systemInstruction игнорируется и не влияет на производительность модели. Примечание: в parts следует передавать только текст, а содержимое каждой части должно находиться в отдельном абзаце.

systemInstruction.parts

object[]

обязательно

Упорядоченный список частей, из которых состоит одно сообщение. У разных частей могут быть разные типы IANA MIME. Об ограничениях для входов, например о максимальном числе токенов или количестве изображений, см. в спецификациях модели на странице моделей Google.

systemInstruction.parts[].text

string

Текстовый промпт или фрагмент кода.

systemInstruction.role

string

Указывает, какая сущность создаёт сообщение. Поддерживаются следующие значения:user: Указывает, что сообщение отправлено реальным человеком, обычно это сообщение, созданное пользователем.model: Указывает, что сообщение сгенерировано моделью. Значение model используется для вставки сообщений модели в диалог во время многоходовых диалогов. Для одноходовых диалогов это поле можно оставить пустым или незаданным.Возможные значения: `user`, `model`

tools

object[]

Фрагмент кода, позволяющий системе взаимодействовать с внешними системами для выполнения действия или набора действий вне знаний и области охвата модели. См. Function calling.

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

Если указано true, сгенерированные изображения будут загружены в облачное хранилище и возвращены в виде подписанных URL вместо встроенных данных base64. Срок действия таких URL истекает через 24 часа.

videoMetadata

object

Для видео на входе начальное и конечное смещение видео в формате Duration. Например, чтобы указать 10-секундный фрагмент, начинающийся с 1:00, задайте “startOffset”: { “seconds”: 60 } и “endOffset”: { “seconds”: 70 }. Метаданные следует указывать только тогда, когда видеоданные представлены в inlineData или fileData.

videoMetadata.endOffset

object

Представляет собой смещение длительности для позиций на временной шкале видео.

videoMetadata.endOffset.nanos

integer

Доли секунды со знаком и наносекундным разрешением. Отрицательные значения секунд с дробной частью должны по-прежнему иметь неотрицательные значения наносекунд.Диапазон: `0`–`999999999`

videoMetadata.endOffset.seconds

integer

Знаковые секунды продолжительности времени. Значение должно быть в диапазоне от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: `-315576000000`–`315576000000`

videoMetadata.startOffset

object

Представляет собой смещение длительности для позиций на временной шкале видео.

videoMetadata.startOffset.nanos

integer

Доли секунды со знаком и наносекундным разрешением. Отрицательные значения секунд с дробной частью должны по-прежнему иметь неотрицательные значения наносекунд.Диапазон: `0`–`999999999`

videoMetadata.startOffset.seconds

integer

Знаковые секунды продолжительности времени. Значение должно быть в диапазоне от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: `-315576000000`–`315576000000`

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/vertexai/gemini-helium/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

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

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения включают следующее. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) — один час. Дополнительные сведения см. в разделе «Требования Gemini к аудио и видео». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. На разрешение изображения ограничений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].imageMetadata

object

Как редактирование изображения использует это входное изображение. Это поле документируют только некоторые модели изображений; для остальных моделей, а также при использовании ключа BYOK Google AI Studio оно удаляется.

candidates[].content.parts[].imageMetadata.referenceType

string

`BASE_IMAGE` для изображения, которое нужно отредактировать, или `MASK` для маски редактирования, где белый цвет отмечает область, которую нужно изменить. Google проверяет значение.

candidates[].content.parts[].inlineData

object

Встроенные данные в необработанных байтах. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

candidates[].content.parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для включения непосредственно в промпт. При включении медиа непосредственно в промпт также необходимо указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения включают следующее. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) — один час. Дополнительные сведения см. в разделе «Требования Gemini к аудио и видео». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. На разрешение изображения ограничений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Как модель читает видео этой части. Установите «AGENTIC», чтобы модель сама решала, какие сегменты просматривать, вместо выборки кадров с фиксированной частотой. Не указывайте этот параметр, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается на gemini-3.7-flash и более новых моделях Flash.

candidates[].content.parts[].mediaResolution

object

Уровень детализации, с которым модель считывает изображение этой части. Более высокий уровень использует больше входных токенов. Этот параметр имеет приоритет над `generationConfig.mediaResolution` для этой части.

candidates[].content.parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` или `MEDIA_RESOLUTION_ULTRA_HIGH`. Google проверяет это значение.

candidates[].content.parts[].speechMetadata

object

Настройки для каждого отдельного фрагмента (per-turn) в моделях текст-в-речь. `speaker` задаёт настроенного диктора, который читает эту часть в запросе с несколькими дикторами. `style` описывает манеру подачи, например «cheerful». Оба поля считаются входными токенами.

candidates[].content.parts[].speechMetadata.speaker

string

candidates[].content.parts[].speechMetadata.style

string

candidates[].content.parts[].text

string

Текстовый промпт или фрагмент кода.

candidates[].content.parts[].thought

boolean

Указывает, что эта часть является шагом рассуждения (thinking) модели.

candidates[].content.parts[].thoughtSignature

string

Непрозрачная подпись, которую модель возвращает для части. В многоходовом запросе отправляйте части каждого предыдущего хода модели обратно с неизменёнными подписями. Подпись может занимать несколько мегабайт.

candidates[].content.parts[].toolCall

object

Вызов инструмента, сделанный моделью, возвращается в том виде, в каком его отправляет Google. Задача изображения `SVG_LAYERING` возвращает свой SVG в `toolCall.args.svg_code`.

candidates[].content.parts[].toolResponse

object

Результат более раннего `toolCall`, отправленный обратно позже, в следующем ходе, в соответствии с определением Google.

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

Временная метка, когда был создан ответ.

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

usageMetadata.cacheTokensDetails

object[]

Только для вывода. Разбивка кэшированных входных токенов по модальностям.

usageMetadata.cacheTokensDetails[].modality

string

Тип модальности содержимого входа или выхода.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.cacheTokensDetails[].tokenCount

integer

Количество токенов для указанной модальности.

usageMetadata.cachedContentTokenCount

integer

Только для вывода. Количество токенов в кэшированной части входа (кэшированное содержимое).

usageMetadata.candidatesTokenCount

integer

Количество токенов в ответе (ответах).

usageMetadata.candidatesTokensDetails

object[]

Разбивка токенов-кандидатов по модальностям.

usageMetadata.candidatesTokensDetails[].modality

string

Тип модальности содержимого входа или выхода.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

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

Тип модальности содержимого входа или выхода.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.promptTokensDetails[].tokenCount

integer

Количество токенов для указанной модальности.

usageMetadata.thoughtsTokenCount

integer

Количество токенов в выходных данных thoughts.

usageMetadata.toolUsePromptTokenCount

integer

Количество токенов в промпте (промптах) использования инструментов.

usageMetadata.toolUsePromptTokensDetails

object[]

Разбивка токенов промпта использования инструментов по модальностям.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Тип модальности содержимого входа или выхода.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Количество токенов для указанной модальности.

usageMetadata.totalTokenCount

integer

Всего токенов (промпт + кандидаты).

usageMetadata.trafficType

string

Тип трафика, используемый для запроса (например, PROVISIONED_THROUGHPUT).

## Примеры

### Входы
    
    
    {
      "contents": [
        {
          "parts": [
            {
              "text": "Describe a robot learning to paint, in two sentences."
            }
          ],
          "role": "user"
        }
      ]
    }
    

### Выходы
    
    
    {
      "candidates": [
        {
          "content": {
            "parts": [
              {
                "text": "A lighthouse stands at the edge of the harbour, its lamp still turning as the sun comes up."
              }
            ],
            "role": "model"
          },
          "finishReason": "STOP"
        }
      ],
      "modelVersion": "gemini-helium",
      "responseId": "0d1f2a3b-4c5d-6e7f-8a9b-0c1d2e3f4a5b",
      "usageMetadata": {
        "candidatesTokenCount": 21,
        "promptTokenCount": 12,
        "totalTokenCount": 33
      }
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Последнее изменение 22 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/google/gemini-helium/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/google/gemini-helium/code)

[Gemini 4 Neon](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-4-neon/code)[Gemini Nano Banana 2.1](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code)
