---
url: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Google Gemini \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:41.460415+00:00
---

# Использовать Google Gemini с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini/code/

## На этой странице

Наверх

  * Быстрый старт
  * Перед публикацией



Google

# Использовать Google Gemini с Comfy Router

Копировать страницуКопировать страницу

Сниппеты Python, TypeScript и cURL для вызова текстовых моделей Google Gemini по HTTP через Comfy Router, поля запроса и форма результата

Копировать страницуКопировать страницу

Справочник по API для Google Gemini. Google Gemini: семейство мультимодальных текстовых моделей Google, от быстрой черновой генерации до глубоких рассуждений в уровнях Flash и Pro.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Сниппеты Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов напрямую по HTTP. Выберите модель, которую хотите вызвать. Всё ниже, от сниппетов до схемы и примеров, зависит от вашего выбора.

  * Gemini 3.1 Pro

  * Gemini 3.5 Flash

  * Gemini 2.5 Pro

  * Gemini 2.5 Flash




**ID модели:** `vertexai/gemini-3.1-pro-preview`**Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и использует его повторно при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-3.1-pro-preview",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и использует его повторно при автоматических повторных попытках.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-3.1-pro-preview", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests`. Router отвечает `201` с `request_id` сразу после приёма запуска, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-3.1-pro-preview",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-3.1-pro-preview", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Опрашивайте, пока status не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests/$REQUEST_ID \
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

Тип медиа файла, указанного в полях data или fileUri. Допустимы следующие значения. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Встроенные данные в виде необработанных байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash с помощью inlineData можно указать до 3000 изображений.

contents[].parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для встраивания непосредственно в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

contents[].parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8,4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Для получения дополнительной информации см. требования Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается при подсчёте лимита токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Как модель читает видео в этой части. Укажите «AGENTIC», чтобы модель сама решала, какие сегменты проверять, вместо покадровой выборки с фиксированной частотой. Пропустите поле, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается в gemini-3.7-flash и более новых моделях Flash.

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

Настройки выборки, длины и вывода для генерации. Все поля необязательны: поля ниже, в которых объявлено значение `default`, применяют его при пропуске, а остальные используют поведение самой модели.

generationConfig.imageConfig

object

Настройки генерации изображений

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

Необязательно. Формат изображения, в котором следует сохранять вывод, на путях Vertex AI: в запросах, обслуживаемых собственными учётными данными Comfy, и в BYOK-запросах, аутентифицированных с помощью сервисного аккаунта GCP. Там принимаются значения `image/png` и `image/jpeg`, которые сопоставляются без учёта регистра и нормализуются к нижнему регистру перед пересылкой запроса; любое другое значение отклоняется с ошибкой 400, в которой указано это поле. Если не указано, по умолчанию используется `image/png`. Исключение составляет BYOK-запрос, аутентифицированный API-ключом Google AI Studio: у этого вышестоящего сервиса нет такого свойства, и он отклоняет весь вызов, если свойство присутствует, поэтому поле удаляется из запроса, вместо того чтобы применяться или отклоняться, а формат вывода будет тем, который выберет AI Studio. В каждом сценарии читайте тип медиа из полученной части ответа (`inlineData.mimeType` или `fileData.mimeType`, если задано `uploadImagesToStorage`), а не полагайтесь на отправленное значение.

generationConfig.imageConfig.imageSize

string

Необязательно. Задаёт размер сгенерированных изображений. Поддерживаемые значения: 1K, 2K, 4K. Если не указано, модель будет использовать значение по умолчанию 1K.

generationConfig.maxOutputTokens

integer

Максимальное количество токенов, которое можно сгенерировать в ответе. Один токен приблизительно равен 4 символам. 100 токенов соответствуют приблизительно 60-80 словам.Диапазон: от `16` до `65536`

generationConfig.responseModalities

`TEXT`, `IMAGE`[]

generationConfig.seed

integer

Если seed зафиксирован на конкретном значении, модель делает всё возможное, чтобы выдавать одинаковый ответ на повторные запросы. Детерминированный вывод не гарантируется. Кроме того, изменение модели или настроек параметров, например температуры, может вызывать вариации в ответе даже при использовании одного и того же значения seed. По умолчанию используется случайное значение seed. Доступно для следующих моделей: gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.stopSequences

string[]

generationConfig.temperature

number

по умолчанию:"1"

Температура используется для выборки при генерации ответа, которая происходит при применении topP и topK. Температура управляет степенью случайности при выборе токенов. Низкие температуры подходят для промптов, требующих менее открытого или творческого ответа, а высокие температуры могут давать более разнообразные или творческие результаты. Температура 0 означает, что всегда выбираются токены с наибольшей вероятностью. В этом случае ответы на заданный промпт в основном детерминированы, но небольшая вариативность всё же возможна. Если модель возвращает слишком общий или слишком короткий ответ либо выдаёт запасной ответ, попробуйте увеличить температуру.Диапазон: от `0` до `2`Формат: `float`

generationConfig.thinkingConfig

object

Необязательно. Настройки функций размышления. Размышление представляет собой процесс, в котором модель разбивает сложную задачу на более мелкие шаги для генерации более качественного ответа.

generationConfig.thinkingConfig.includeThoughts

boolean

Необязательно. Если задано значение true, модель включит свои рассуждения в ответ.

generationConfig.thinkingConfig.thinkingBudget

integer

Необязательно. Бюджет токенов для процесса рассуждений модели. Модель постарается не выходить за рамки этого бюджета.

generationConfig.thinkingConfig.thinkingLevel

string

Необязательно. Уровень рассуждений для модели.Возможные значения: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

по умолчанию:"40"

Top-K определяет, как модель выбирает токены для вывода. При top-K равном 1 следующий выбранный токен будет наиболее вероятным среди всех токенов словаря модели. При top-K равном 3 следующий токен выбирается из 3 наиболее вероятных токенов с помощью температуры.Диапазон: от `1` до `…`

generationConfig.topP

number

по умолчанию:"0.95"

Если указано, используется ядерная выборка (nucleus sampling). Top-P определяет, как модель выбирает токены для вывода. Токены выбираются от наиболее вероятных (см. top-K) к наименее вероятным, пока сумма их вероятностей не достигнет значения top-P. Например, если токены A, B и C имеют вероятности 0.3, 0.2 и 0.1, а значение top-P равно 0.5, то модель выберет в качестве следующего токена либо A, либо B с помощью температуры, а C исключит из числа кандидатов. Укажите меньшее значение для менее случайных ответов и большее значение для более случайных ответов.Диапазон: от `0` до `1`Формат: `float`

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

Инструкции для модели, направляющие её к более качественной работе. Например, «Отвечай как можно более кратко» или «Не используй технические термины в ответе». Текстовые строки учитываются в лимите токенов. Поле role в systemInstruction игнорируется и не влияет на работу модели. Примечание: в parts следует использовать только текст, а содержимое каждой части должно быть отдельным абзацем.

systemInstruction.parts

object[]

обязательно

Список упорядоченных частей, составляющих одно сообщение. Разные части могут иметь разные MIME-типы IANA. Ограничения на входы, например максимальное число токенов или количество изображений, смотрите в спецификациях моделей на странице моделей Google.

systemInstruction.parts[].text

string

Текстовый промпт или фрагмент кода.

systemInstruction.role

string

Идентификатор сущности, создающей сообщение. Поддерживаются следующие значения: user: сообщение отправлено реальным человеком, обычно это сообщение, созданное пользователем. model: сообщение сгенерировано моделью. Значение model используется для вставки сообщений от модели в диалог в ходе многошаговых бесед. Для одношаговых бесед это поле можно оставить пустым или не задавать.Возможные значения: `user`, `model`

tools

object[]

Фрагмент кода, позволяющий системе взаимодействовать с внешними системами для выполнения действия или набора действий за пределами знаний и области применения модели. См. Function calling.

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

Если задано значение true, сгенерированные изображения будут загружены в облачное хранилище и возвращены в виде подписанных URL вместо встроенных данных base64. Срок действия URL истекает через 24 часа.

videoMetadata

object

Для видео на входе: смещения начала и конца видео в формате Duration. Например, чтобы указать 10-секундный фрагмент, начинающийся на 1:00, задайте “startOffset”: { “seconds”: 60 } и “endOffset”: { “seconds”: 70 }. Метаданные следует указывать только тогда, когда видеоданные передаются в inlineData или fileData.

videoMetadata.endOffset

object

Представляет смещение длительности для позиций на временной шкале видео.

videoMetadata.endOffset.nanos

integer

Дробная часть секунды со знаком с наносекундной точностью. Отрицательные значения секунд с дробной частью должны иметь неотрицательное значение nanos.Диапазон: от `0` до `999999999`

videoMetadata.endOffset.seconds

integer

Секунды со знаком в пределах интервала времени. Должны быть в диапазоне от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: от `-315576000000` до `315576000000`

videoMetadata.startOffset

object

Представляет смещение длительности для позиций на временной шкале видео.

videoMetadata.startOffset.nanos

integer

Дробная часть секунды со знаком с наносекундной точностью. Отрицательные значения секунд с дробной частью должны иметь неотрицательное значение nanos.Диапазон: от `0` до `999999999`

videoMetadata.startOffset.seconds

integer

Знаковые секунды интервала времени. Должно быть от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: от `-315576000000` до `315576000000`

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/vertexai/gemini-3.1-pro-preview/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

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

Содержимое текущей беседы с моделью. Для одноходовых запросов это единственный экземпляр. Для многоходовых запросов это повторяющееся поле, содержащее историю беседы и последний запрос.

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

Встроенные данные в виде сырых байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

candidates[].content.parts[].inlineData.data

string (byte)

Кодировка base64 для изображения, PDF или видео, которые нужно встроить прямо в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Как модель читает видео из этой части. Укажите “AGENTIC”, чтобы модель сама решала, какие сегменты просматривать, вместо выборки кадров с фиксированной частотой. Не указывайте значение, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается на gemini-3.7-flash и более новых моделях Flash.

candidates[].content.parts[].text

string

Текстовый промпт или фрагмент кода.

candidates[].content.parts[].thought

boolean

Указывает, что эта часть является шагом размышления/рассуждения модели.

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

Только для вывода. Количество токенов в кэшированной части входа (кэшированное содержимое).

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

Количество токенов в запросе. Если задан cachedContent, это всё равно общий эффективный размер промпта, то есть он включает количество токенов в кэшированном содержимом.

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

Количество токенов в выводе мыслей.

usageMetadata.toolUsePromptTokenCount

integer

Количество токенов в промпте (промптах) использования инструментов.

usageMetadata.toolUsePromptTokensDetails

object[]

Разбивка токенов промпта использования инструментов по модальностям.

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

### Вход
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Выход
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
      }
    }
    

**ID модели:** `vertexai/gemini-3.5-flash`**Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-3.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-3.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-3.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-3.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который называет сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, будет отклонён здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests/$REQUEST_ID \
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

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8,4 часа, а максимальная длина видеофайла (без аудио) составляет один час. Для получения дополнительной информации см. требования Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображения нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Встроенные данные в виде необработанных байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений, используя inlineData.

contents[].parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF-файла или видео, которые нужно включить прямо в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

contents[].parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8,4 часа, а максимальная длина видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. На разрешение изображения ограничений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Как модель читает видео в этой части. Установите “AGENTIC”, чтобы модель сама решала, какие сегменты просматривать, вместо выборки кадров с фиксированной частотой. Пропустите поле, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается на gemini-3.7-flash и более новых моделях Flash.

contents[].parts[].text

string

Текстовый промпт или фрагмент кода.

contents[].parts[].thought

boolean

Указывает, что эта часть является шагом размышления (reasoning) модели.

contents[].role

string

Возможные значения: `user`, `model`

generationConfig

object

Настройки выборки, длины и вывода для генерации. Все поля необязательны: поля ниже, для которых указан `default`, применяют его при пропуске, а остальные используют собственное поведение модели.

generationConfig.imageConfig

object

Конфигурация генерации изображений

generationConfig.imageConfig.aspectRatio

string

Соотношение сторон для сгенерированных изображений

generationConfig.imageConfig.imageOutputOptions

object

Необязательно. Формат вывода для сгенерированных изображений.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Необязательно. Качество сжатия выходного изображения.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Необязательно. Формат изображения, в котором следует сохранять результат, на путях Vertex AI: запросы, обслуживаемые собственными учётными данными Comfy, и BYOK-запросы, аутентифицированные сервисным аккаунтом GCP. Принимаемые там значения: `image/png` и `image/jpeg`, они сопоставляются без учёта регистра и нормализуются к нижнему регистру перед пересылкой запроса; любое другое значение отклоняется с ошибкой 400, в которой указано это поле. Если поле не указано, используется `image/png`. Исключение составляет BYOK-запрос, аутентифицированный API-ключом Google AI Studio: у этого апстрима нет такого свойства, и он отклоняет весь вызов, если оно присутствует, поэтому поле удаляется из запроса, а не учитывается или отклоняется, и формат вывода будет таким, какой выберет AI Studio. На любом пути читайте тип медиа из полученной части ответа (`inlineData.mimeType` или `fileData.mimeType`, если задан `uploadImagesToStorage`), а не полагайтесь на отправленное значение.

generationConfig.imageConfig.imageSize

string

Необязательно. Задаёт размер сгенерированных изображений. Поддерживаемые значения: 1K, 2K, 4K. Если не указано, модель использует значение по умолчанию 1K.

generationConfig.maxOutputTokens

integer

Максимальное количество токенов, которое может быть сгенерировано в ответе. Один токен — это примерно 4 символа. 100 токенов соответствуют примерно 60-80 словам.Диапазон: от `16` до `65536`

generationConfig.responseModalities

`TEXT`, `IMAGE`[]

generationConfig.seed

integer

Если seed зафиксирован на определённом значении, модель делает всё возможное, чтобы выдать одинаковый ответ на повторные запросы. Детерминированный вывод не гарантируется. Кроме того, изменение модели или параметров, например температуры, может вызвать вариации ответа даже при одном и том же значении seed. По умолчанию используется случайное значение seed. Доступно для следующих моделей:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.stopSequences

string[]

generationConfig.temperature

number

по умолчанию:"1"

Температура используется для выборки при генерации ответа, которая происходит при применении topP и topK. Температура управляет степенью случайности при выборе токенов. Низкие температуры подходят для промптов, требующих менее открытого или творческого ответа, а высокие могут привести к более разнообразным или творческим результатам. Температура 0 означает, что всегда выбираются токены с наибольшей вероятностью. В этом случае ответы на данный промпт в основном детерминированы, но небольшая вариативность всё же возможна. Если модель возвращает слишком общий, слишком короткий ответ или выдаёт резервный ответ, попробуйте увеличить температуруДиапазон: от `0` до `2`Формат: `float`

generationConfig.thinkingConfig

object

Необязательно. Настройки функций размышления. Размышление - это процесс, в котором модель разбивает сложную задачу на меньшие шаги, чтобы сгенерировать более качественный ответ.

generationConfig.thinkingConfig.includeThoughts

boolean

Необязательно. Если указано true, модель включит свои размышления в ответ.

generationConfig.thinkingConfig.thinkingBudget

integer

Необязательно. Бюджет токенов для процесса размышления модели. Модель постарается не выходить за пределы этого бюджета.

generationConfig.thinkingConfig.thinkingLevel

string

Необязательно. Уровень размышления для модели.Возможные значения: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

по умолчанию:"40"

Top-K меняет то, как модель выбирает токены для вывода. Значение top-K, равное 1, означает, что следующий выбранный токен является наиболее вероятным среди всех токенов словаря модели. Значение top-K, равное 3, означает, что следующий токен выбирается из 3 наиболее вероятных токенов с помощью температуры.Диапазон: от `1` до `…`

generationConfig.topP

number

по умолчанию:"0.95"

Если указано, используется ядерная выборка. Top-P меняет то, как модель выбирает токены для вывода. Токены выбираются от наиболее (см. top-K) до наименее вероятных, пока сумма их вероятностей не достигнет значения top-P. Например, если токены A, B и C имеют вероятность 0.3, 0.2 и 0.1, а значение top-P равно 0.5, то модель выберет в качестве следующего токена либо A, либо B с помощью температуры, а C исключит как кандидата. Укажите меньшее значение для менее случайных ответов и большее значение для более случайных ответов.Диапазон: от `0` до `1`Формат: `float`

safetySettings

object[]

Настройки для каждого запроса для блокировки небезопасного содержимого. Применяются к GenerateContentResponse.candidates.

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

Инструкции для модели, направляющие её к более высокой производительности. Например, «Отвечай как можно более кратко» или «Не используй технические термины в ответе». Текстовые строки учитываются в лимите токенов. Поле role в systemInstruction игнорируется и не влияет на работу модели. Примечание: в parts следует использовать только текст, а содержимое каждой части должно быть отдельным абзацем.

systemInstruction.parts

object[]

обязательно

Список упорядоченных частей, составляющих одно сообщение. Разные части могут иметь разные типы IANA MIME. Об ограничениях на входы, например о максимальном числе токенов или количестве изображений, см. спецификации модели на странице моделей Google.

systemInstruction.parts[].text

string

Текстовый промпт или фрагмент кода.

systemInstruction.role

string

Роль сущности, создающей сообщение. Поддерживаются следующие значения: user: указывает, что сообщение отправлено реальным человеком, обычно это сообщение, созданное пользователем. model: указывает, что сообщение сгенерировано моделью. Значение model используется для вставки сообщений от модели в разговор в ходе многоходовых диалогов. Для одноходовых разговоров это поле можно оставить пустым или не задавать.Возможные значения: `user`, `model`

tools

object[]

Фрагмент кода, который позволяет системе взаимодействовать с внешними системами для выполнения действия или набора действий вне знаний и области компетенции модели. См. Function calling.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].name

string

обязательно

tools[].functionDeclarations[].parameters

object

Схема JSON для параметров функции

uploadImagesToStorage

boolean

Если указано true, сгенерированные изображения будут загружены в облачное хранилище и возвращены как подписанные URL вместо встроенных данных base64. URL истекают через 24 часа.

videoMetadata

object

Для видео на входе: начальное и конечное смещение видео в формате Duration. Например, чтобы указать 10-секундный фрагмент, начинающийся с 1:00, задайте “startOffset”: { “seconds”: 60 } и “endOffset”: { “seconds”: 70 }. Метаданные следует указывать только тогда, когда видеоданные передаются в inlineData или fileData.

videoMetadata.endOffset

object

Представляет смещение длительности для позиций на временной шкале видео.

videoMetadata.endOffset.nanos

integer

Знаковые доли секунды с наносекундной точностью. Отрицательные значения секунд с дробной частью должны всё равно иметь неотрицательные значения nanos.Диапазон: от `0` до `999999999`

videoMetadata.endOffset.seconds

integer

Знаковые секунды интервала времени. Должно быть от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: от `-315576000000` до `315576000000`

videoMetadata.startOffset

object

Представляет смещение длительности для позиций на временной шкале видео.

videoMetadata.startOffset.nanos

integer

Дробная часть секунды со знаком в наносекундном разрешении. Отрицательные значения секунд с дробной частью всё равно должны иметь неотрицательные значения наносекунд.Диапазон: от `0` до `999999999`

videoMetadata.startOffset.seconds

integer

Секунды интервала времени со знаком. Значение должно быть от -315,576,000,000 до +315,576,000,000 включительно.Диапазон: от `-315576000000` до `315576000000`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/vertexai/gemini-3.5-flash/openapi.json`, того же документа, по которому он проверяет вызов перед тем, как запрос поступит к провайдеру.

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

Содержимое текущего диалога с моделью. Для запросов с одним ходом это один экземпляр. Для запросов с несколькими ходами это повторяющееся поле, содержащее историю диалога и последний запрос.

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

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения включают следующие. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8.4 часа, а максимальная длина видеофайла (без звука) составляет один час. Дополнительные сведения см. в разделе Требования Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].inlineData

object

Встроенные данные в виде необработанных байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

candidates[].content.parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для встраивания непосредственно в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения включают следующие. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длина аудиофайла составляет 8.4 часа, а максимальная длина видеофайла (без звука) составляет один час. Дополнительные сведения см. в разделе Требования Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Как модель читает видео в этой части. Укажите `"AGENTIC"`, чтобы модель сама решала, какие сегменты проверять, вместо покадровой выборки с фиксированной частотой. Не указывайте поле, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается в gemini-3.7-flash и более новых моделях Flash.

candidates[].content.parts[].text

string

Текстовый промпт или фрагмент кода.

candidates[].content.parts[].thought

boolean

Указывает, что эта часть является шагом размышления/рассуждения модели.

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

Только вывод. Количество токенов в кэшированной части входных данных (кэшированное содержимое).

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

Количество токенов для данной модальности.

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

Количество токенов для данной модальности.

usageMetadata.thoughtsTokenCount

integer

Количество токенов в выводе мыслей.

usageMetadata.toolUsePromptTokenCount

integer

Количество токенов в промпте (промптах) использования инструментов.

usageMetadata.toolUsePromptTokensDetails

object[]

Разбивка токенов промпта использования инструментов по модальностям.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Тип модальности входного или выходного содержимого.Возможные значения: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Количество токенов для данной модальности.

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
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Выходы
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
      }
    }
    

**ID модели:** `vertexai/gemini-2.5-pro`**Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-2.5-pro",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-2.5-pro", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) подробно описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его при автоматических повторных попытках.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-2.5-pro",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивает до завершения запроса, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его при автоматических повторных попытках.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-2.5-pro", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивает до завершения запроса, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с выводом модели в исходном формате, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

 _Поля соответствуют опубликованной спецификации API Google и проверяются на соответствие ей в CI. Собственная схема Router для этой модели пока не опубликована, поэтому запросы передаются провайдеру без валидации._

contents

object[]

обязательно

Диалог на текущий момент, сначала старые. Часть бывает `text` или `inlineData`, чтобы отправить изображение, аудио или видео вместе с промптом.

contents[].role

string

обязательно

Автор реплики.Возможные значения: `user`, `model`

contents[].parts

object[]

обязательно

Части содержимого реплики.

contents[].parts[].text

string

Текстовая часть.

contents[].parts[].inlineData

object

Встроенная часть медиа.

contents[].parts[].inlineData.mimeType

string

Тип медиа, например `image/png`.

contents[].parts[].inlineData.data

string

Медиабайты в кодировке Base64.

systemInstruction

object

Системный промпт, применяемый ко всему диалогу.

systemInstruction.parts

object[]

systemInstruction.parts[].text

string

generationConfig

object

Настройки выборки и длины.

generationConfig.temperature

number

Случайность выборки. Значения по умолчанию модель-специфичны.Диапазон: от `0` до `2`

generationConfig.topP

number

Порог нуклеусной выборки. Значения по умолчанию модель-специфичны.

generationConfig.topK

integer

Порог отсечения top-k выборки. Значения по умолчанию модель-специфичны.

generationConfig.maxOutputTokens

integer

Верхняя граница сгенерированных токенов.

generationConfig.seed

integer

Сид для воспроизводимой выборки.

generationConfig.stopSequences

string[]

Строки, которые завершают генерацию при появлении.

generationConfig.thinkingConfig

object

Управление уровнем рассуждений на моделях с поддержкой.

generationConfig.thinkingConfig.thinkingLevel

string

Возможные значения: `MINIMAL`, `LOW`, `MEDIUM`, `HIGH`

generationConfig.thinkingConfig.includeThoughts

boolean

Возвращать рассуждения модели вместе с ответом.

tools

object[]

Объявления функций, которые модель может вызвать.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].name

string

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].parameters

object

JSON Schema для аргументов функции.

### Выходы

Router возвращает нативный ответ Google без изменений. Текст находится в `candidates[0].content.parts[0].text`.

candidates

object[]

Сгенерированные кандидаты; один, если вы не запросили больше.

candidates[].content

object

candidates[].content.role

string

Возможные значения: `model`

candidates[].content.parts

object[]

candidates[].content.parts[].text

string

Сгенерированный текст.

candidates[].content.parts[].functionCall

object

Присутствует, когда модель решила вызвать один из ваших `tools`.

candidates[].content.parts[].functionCall.name

string

candidates[].content.parts[].functionCall.args

object

candidates[].finishReason

string

Почему генерация остановилась: `STOP`, `MAX_TOKENS`, `SAFETY`, …

usageMetadata

object

Учёт токенов для вызова.

usageMetadata.promptTokenCount

integer

Токены в промпте.

usageMetadata.candidatesTokenCount

integer

Токены в сгенерированных кандидатах.

promptFeedback

object

Присутствует, когда был заблокирован сам промпт. Перед чтением результата проверьте, присутствует ли `candidates`; `usageMetadata` также может присутствовать в заблокированном ответе.

promptFeedback.blockReason

string

Почему промпт был заблокирован. Кандидаты не возвращаются; переформулируйте промпт и повторите попытку.Возможные значения: `SAFETY`, `OTHER`, `BLOCKLIST`, `PROHIBITED_CONTENT`, `IMAGE_SAFETY`

## Примеры

### Вход
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Выход
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
      }
    }
    

**ID модели:** `vertexai/gemini-2.5-flash`**Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-2.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-2.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

То же тело, отправленное на `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из любого другого. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и повторно использует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-2.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели, этого достаточно другому процессу
    
            # Опрашивать до завершения запроса, ожидая указанный сервером Retry-After.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и повторно использует его при автоматических повторах.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-2.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели, этого достаточно другому процессу
    
    // Опрашивать до завершения запроса, ожидая указанный сервером Retry-After.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Отправить. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Опрашивать до статуса COMPLETED, ожидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Забрать. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

 _Поля соответствуют опубликованной спецификации API Google и проверяются по ней в CI. Собственная схема Router для этой модели пока не опубликована, поэтому запросы передаются провайдеру без валидации._

contents

object[]

обязательно

Диалог на данный момент, сначала старые. Часть это `text` либо `inlineData`, чтобы отправить изображение, аудио или видео вместе с промптом.

contents[].role

string

обязательно

Кто автор реплики.Возможные значения: `user`, `model`

contents[].parts

object[]

обязательно

Части содержимого реплики.

contents[].parts[].text

string

Текстовая часть.

contents[].parts[].inlineData

object

Встроенная часть с медиа.

contents[].parts[].inlineData.mimeType

string

Тип медиа, например `image/png`.

contents[].parts[].inlineData.data

string

Байты медиа в кодировке Base64.

systemInstruction

object

Системный промпт, применяемый ко всему диалогу.

systemInstruction.parts

object[]

systemInstruction.parts[].text

string

generationConfig

object

Настройки выборки и длины.

generationConfig.temperature

number

Случайность выборки. Значения по умолчанию зависят от модели.Диапазон: от `0` до `2`.

generationConfig.topP

number

Порог nucleus-выборки. Значения по умолчанию зависят от модели.

generationConfig.topK

integer

Порог top-k выборки. Значения по умолчанию зависят от модели.

generationConfig.maxOutputTokens

integer

Верхняя граница количества сгенерированных токенов.

generationConfig.seed

integer

Начальное значение (seed) для воспроизводимой выборки.

generationConfig.stopSequences

string[]

Строки, при появлении которых генерация завершается.

generationConfig.thinkingConfig

object

Управление уровнем рассуждений для моделей, которые это поддерживают.

generationConfig.thinkingConfig.thinkingLevel

string

Возможные значения: `MINIMAL`, `LOW`, `MEDIUM`, `HIGH`

generationConfig.thinkingConfig.includeThoughts

boolean

Возвращать рассуждения модели вместе с ответом.

tools

object[]

Объявления функций, которые модель может вызывать.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].name

string

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].parameters

object

JSON Schema для аргументов функции.

### Выходы

Router возвращает нативный ответ Google без изменений. Текст находится в `candidates[0].content.parts[0].text`.

candidates

object[]

Сгенерированные кандидаты; один, если вы не запросили больше.

candidates[].content

object

candidates[].content.role

string

Возможные значения: `model`

candidates[].content.parts

object[]

candidates[].content.parts[].text

string

Сгенерированный текст.

candidates[].content.parts[].functionCall

object

Присутствует, когда модель решила вызвать один из ваших `tools`.

candidates[].content.parts[].functionCall.name

string

candidates[].content.parts[].functionCall.args

object

candidates[].finishReason

string

Причина остановки генерации: `STOP`, `MAX_TOKENS`, `SAFETY`, …

usageMetadata

object

Учет токенов для вызова.

usageMetadata.promptTokenCount

integer

Количество токенов в промпте.

usageMetadata.candidatesTokenCount

integer

Количество токенов в сгенерированных кандидатах.

promptFeedback

object

Присутствует, когда был заблокирован сам промпт. Перед чтением результата проверьте, присутствует ли `candidates`; `usageMetadata` также может присутствовать в заблокированном ответе.

promptFeedback.blockReason

string

Причина блокировки промпта. Кандидаты не возвращаются; переформулируйте промпт и повторите попытку.Возможные значения: `SAFETY`, `OTHER`, `BLOCKLIST`, `PROHIBITED_CONTENT`, `IMAGE_SAFETY`

## Примеры

### Входы
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Выходы
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/google/gemini/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/google/gemini/code)

[Gemini Nano Banana 2.1](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code)[Nano Banana 2 Lite](https://docs.comfy.org/ru/development/comfy-router/models/google/nano-banana-2-lite/code)
