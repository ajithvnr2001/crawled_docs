---
url: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gemini Nano Banana 2.1 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:41.784235+00:00
---

# Использовать Gemini Nano Banana 2.1 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code/

## На этой странице

Наверх

  * Быстрый старт
  * Провайдеры, обслуживающие модель
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



Google

# Использовать Gemini Nano Banana 2.1 с Comfy Router

Копировать страницуКопировать страницу

Вызов vertexai/gemini-nano-banana-2.1 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `vertexai/gemini-nano-banana-2.1`, предоставляемого Comfy Router от Google. **Вход:** текст, изображение, видео · **Выход:** изображение + текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Примеры на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); пример cURL выполняет тот же вызов напрямую через HTTP. **ID модели:** `vertexai/gemini-nano-banana-2.1` **Эндпоинт:** `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    with Comfy() as client:
        result = client.models.run(
            "vertexai/gemini-nano-banana-2.1",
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
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и повторно использует его для автоматических повторных попыток.
    const { data } = await comfy.models.run("vertexai/gemini-nano-banana-2.1", {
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
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Describe a robot learning to paint, in two sentences.\"}],\"role\":\"user\"}]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) подробно описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его для автоматических повторных попыток.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-nano-banana-2.1",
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
    
            # Опрашивайте состояние до завершения запроса, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его для автоматических повторных попыток.
    const handle = await comfy.models.submit("vertexai/gemini-nano-banana-2.1", {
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
    
    // Опрашивайте состояние до завершения запроса, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Describe a robot learning to paint, in two sentences.\"}],\"role\":\"user\"}]}"
    
    # 2. Опрос до статуса COMPLETED с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Провайдеры, обслуживающие модель

Эту модель напрямую обслуживает Comfy Router, если в запросе не указан другой провайдер. Перечисленные ниже провайдеры также обслуживают её через ту же конечную точку и с тем же ID модели. Провайдер выбирается с помощью параметра запроса `model_provider`.

  * **Comfy** (по умолчанию): `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1`
  * **MiniMax** , как `minimax/minimax-nano-banana-2.1`: `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1?model_provider=minimax`

`strict_mode` по умолчанию имеет значение false, поэтому Router преобразует нативное тело запроса, описанное на этой странице, в собственную схему провайдера и преобразует ответ обратно. См. [`model_provider`, `strict_mode` и `fallback_provider`](https://docs.comfy.org/ru/development/comfy-router/reference#post-v2modelsprovidermodel) в справочнике API, а также [Провайдеры, обслуживающие модель](https://docs.comfy.org/ru/development/comfy-router/providers) для всех моделей, которые маршрутизируются этим способом.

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

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8,4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Дополнительные сведения см. в разделе «Требования к аудио и видео Gemini». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Встроенные данные в виде необработанных байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

contents[].parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для встраивания прямо в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

contents[].parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8,4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Дополнительные сведения см. в разделе «Требования к аудио и видео Gemini». Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Как модель читает видео в этой части. Установите `AGENTIC`, чтобы модель сама решала, какие сегменты просматривать, вместо выборки кадров с фиксированной частотой. Пропустите поле, чтобы использовать выборку кадров с фиксированной частотой по умолчанию. Поддерживается в gemini-3.7-flash и более новых моделях Flash.

contents[].parts[].text

string

Текстовый промпт или фрагмент кода.

contents[].parts[].thought

boolean

Указывает, что эта часть является шагом рассуждения модели.

contents[].role

string

Возможные значения: `user`, `model`

generationConfig

object

Настройки выборки, длины и вывода для генерации. Все поля необязательны: поля ниже, у которых объявлено значение `default`, применяют его при пропуске, а остальные используют собственное поведение модели.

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

Необязательно. Формат изображения, в котором следует сохранять результат, на путях Vertex AI: запросы, обслуживаемые собственными учётными данными Comfy, и BYOK-запросы, аутентифицированные сервисным аккаунтом GCP. Принимаемые там значения: `image/png` и `image/jpeg`; они сравниваются без учёта регистра и приводятся к нижнему регистру перед отправкой запроса, а любое другое значение отклоняется с ошибкой 400, в которой указано это поле. Если поле не задано, используется `image/png`. Исключением являются BYOK-запросы, аутентифицированные API-ключом Google AI Studio: у этого апстрима нет такого свойства, и он отклоняет весь вызов, если поле присутствует, поэтому поле удаляется из запроса, а не принимается или отклоняется, и формат вывода определяется тем, что выберет AI Studio. В любом случае читайте тип медиа из полученной части ответа (`inlineData.mimeType` или `fileData.mimeType`, если задан `uploadImagesToStorage`), а не полагайтесь на отправленное значение.

generationConfig.imageConfig.imageSize

string

Необязательно. Задаёт размер сгенерированных изображений. Поддерживаемые значения: 1K, 2K, 4K. Если не указано, модель использует значение по умолчанию 1K.

generationConfig.maxOutputTokens

integer

Максимальное число токенов, которое может быть сгенерировано в ответе. Один токен примерно равен 4 символам. 100 токенов соответствуют примерно 60-80 словам.Диапазон: от `16` до `65536`

generationConfig.responseModalities

`TEXT`, `IMAGE`[]

generationConfig.seed

integer

Если `seed` зафиксирован на конкретном значении, модель делает всё возможное, чтобы дать одинаковый ответ на повторные запросы. Детерминированный вывод не гарантируется. Кроме того, изменение модели или настроек параметров, например температуры, может вызывать различия в ответе даже при одном и том же значении `seed`. По умолчанию используется случайное значение `seed`. Доступно для следующих моделей:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.stopSequences

string[]

generationConfig.temperature

number

по умолчанию:"1"

Температура используется для выборки при генерации ответа, которая выполняется после применения topP и topK. Температура управляет степенью случайности при выборе токенов. Низкие значения температуры подходят для промптов, где не требуется открытый или творческий ответ, а высокие значения могут давать более разнообразные или творческие результаты. Температура 0 означает, что всегда выбираются токены с наибольшей вероятностью. В этом случае ответы на заданный промпт в основном детерминированы, но небольшая вариативность всё же возможна. Если модель возвращает слишком общий или слишком короткий ответ либо выдаёт запасной ответ, попробуйте увеличить температуруДиапазон: от `0` до `2`Формат: `float`

generationConfig.thinkingConfig

object

Необязательно. Настройка функций рассуждения. Рассуждение это процесс, в котором модель разбивает сложную задачу на более мелкие шаги, чтобы сгенерировать ответ более высокого качества.

generationConfig.thinkingConfig.includeThoughts

boolean

Необязательно. Если true, модель включит свои рассуждения в ответ.

generationConfig.thinkingConfig.thinkingBudget

integer

Необязательно. Бюджет токенов для процесса рассуждения модели. Модель делает всё возможное, чтобы остаться в пределах этого бюджета.

generationConfig.thinkingConfig.thinkingLevel

string

Необязательно. Уровень рассуждения для модели.Возможные значения: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

по умолчанию:"40"

Top-K меняет то, как модель выбирает токены для вывода. Top-K равный 1 означает, что следующий выбранный токен является наиболее вероятным среди всех токенов словаря модели. Top-K равный 3 означает, что следующий токен выбирается из 3 наиболее вероятных токенов с помощью температуры.Диапазон: от `1` до `…`

generationConfig.topP

number

по умолчанию:"0.95"

Если указано, используется ядерная выборка. Top-P меняет то, как модель выбирает токены для вывода. Токены выбираются от наиболее вероятных (см. top-K) к наименее вероятным, пока сумма их вероятностей не достигнет значения top-P. Например, если токены A, B и C имеют вероятность 0.3, 0.2 и 0.1, а значение top-P равно 0.5, то модель выберет следующий токен A или B с помощью температуры, а C исключит из кандидатов. Укажите меньшее значение для менее случайных ответов и большее значение для более случайных ответов.Диапазон: от `0` до `1`Формат: `float`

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

Инструкции для модели, направляющие её к более высокому качеству работы. Например, «Answer as concisely as possible» или «Don’t use technical terms in your response». Текстовые строки учитываются в лимите токенов. Поле role у systemInstruction игнорируется и не влияет на работу модели. Примечание: в parts следует использовать только текст, а содержимое каждой части должно быть отдельным абзацем.

systemInstruction.parts

object[]

обязательно

Список упорядоченных частей, составляющих одно сообщение. Разные части могут иметь разные типы IANA MIME. Ограничения на входы, например максимальное число токенов или количество изображений, см. в спецификациях модели на странице моделей Google.

systemInstruction.parts[].text

string

Текстовый промпт или фрагмент кода.

systemInstruction.role

string

Идентичность сущности, создающей сообщение. Поддерживаются следующие значения: user: означает, что сообщение отправлено реальным человеком, обычно это сообщение, созданное пользователем. model: означает, что сообщение сгенерировано моделью. Значение model используется для вставки сообщений от модели в диалог во время многошаговых бесед. Для одношаговых бесед это поле можно оставить пустым или не задавать.Возможные значения: `user`, `model`

tools

object[]

Фрагмент кода, который позволяет системе взаимодействовать с внешними системами для выполнения действия или набора действий вне знаний и области применения модели. См. раздел Function calling.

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

Если задано значение true, сгенерированные изображения загружаются в облачное хранилище и возвращаются в виде подписанных URL вместо встроенных данных base64. Срок действия URL истекает через 24 часа.

videoMetadata

object

Для видео на входе: смещения начала и конца фрагмента видео в формате Duration. Например, чтобы указать 10-секундный фрагмент, начинающийся с 1:00, задайте “startOffset”: { “seconds”: 60 } и “endOffset”: { “seconds”: 70 }. Метаданные следует указывать, только если видеоданные передаются в inlineData или fileData.

videoMetadata.endOffset

object

Представляет смещение длительности для позиций на временной шкале видео.

videoMetadata.endOffset.nanos

integer

Дробная часть секунды со знаком с наносекундной точностью. Отрицательные значения секунд с дробной частью всё равно должны иметь неотрицательные значения nanos.Диапазон: от `0` до `999999999`

videoMetadata.endOffset.seconds

integer

Секунды интервала времени со знаком. Должны быть в диапазоне от -315 576 000 000 до +315 576 000 000 включительно.Диапазон: от `-315576000000` до `315576000000`

videoMetadata.startOffset

object

Представляет смещение длительности для позиций на временной шкале видео.

videoMetadata.startOffset.nanos

integer

Дробная часть секунды со знаком с наносекундной точностью. Отрицательные значения секунд с дробной частью всё равно должны иметь неотрицательные значения nanos.Диапазон: от `0` до `999999999`

videoMetadata.startOffset.seconds

integer

Секунды интервала времени со знаком. Должны быть в диапазоне от -315 576 000 000 до +315 576 000 000 включительно.Диапазон: от `-315576000000` до `315576000000`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/vertexai/gemini-nano-banana-2.1/openapi.json`, того же документа, по которому проверяется вызов перед тем, как запрос достигает провайдера.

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

Встроенные данные в виде сырых байтов. Для gemini-2.0-flash-lite и gemini-2.0-flash можно указать до 3000 изображений с помощью inlineData.

candidates[].content.parts[].inlineData.data

string (byte)

Кодировка base64 изображения, PDF или видео для встраивания прямо в промпт. При встраивании медиа необходимо также указать тип медиа (mimeType) данных. Ограничение размера: 20MBФормат: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Тип медиа файла, указанного в полях data или fileUri. Допустимые значения перечислены ниже. Для gemini-2.0-flash-lite и gemini-2.0-flash максимальная длительность аудиофайла составляет 8.4 часа, а максимальная длительность видеофайла (без аудио) составляет один час. Дополнительные сведения см. в требованиях Gemini к аудио и видео. Текстовые файлы должны быть в кодировке UTF-8. Содержимое текстового файла учитывается в лимите токенов. Ограничений на разрешение изображений нет.Возможные значения: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Как модель читает видео в этой части. Установите «AGENTIC», чтобы модель сама решала, какие сегменты проверять, вместо выборки кадров с фиксированной частотой. Не указывайте поле, чтобы использовать выборку с фиксированной частотой по умолчанию. Поддерживается в gemini-3.7-flash и более новых моделях Flash.

candidates[].content.parts[].text

string

Текстовый промпт или фрагмент кода.

candidates[].content.parts[].thought

boolean

Указывает, что эта часть является шагом рассуждения модели.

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

Метка времени, когда был создан ответ.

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

Только для вывода. Количество токенов в кэшированной части входных данных (кэшированное содержимое).

usageMetadata.candidatesTokenCount

integer

Количество токенов в ответах.

usageMetadata.candidatesTokensDetails

object[]

Распределение токенов кандидатов по модальностям.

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

Распределение токенов промпта по модальностям.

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

Распределение токенов промптов использования инструментов по модальностям.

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
          "parts": [
            {
              "text": "Describe a robot learning to paint, in two sentences."
            }
          ],
          "role": "user"
        }
      ]
    }
    

### Выход
    
    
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
      "modelVersion": "gemini-nano-banana-2.1",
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code)

[Gemini 4 Neon](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-4-neon/code)[Google Gemini](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini/code)
