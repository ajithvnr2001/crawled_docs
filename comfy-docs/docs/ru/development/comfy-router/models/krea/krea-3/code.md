---
url: https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-3/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Krea 3 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:45.778062+00:00
---

# Использовать Krea 3 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-3/code/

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



Krea

# Использовать Krea 3 с Comfy Router

Копировать страницуКопировать страницу

Вызов krea/krea-3 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `krea/krea-3`, предоставляемого Comfy Router от Krea. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `krea/krea-3` **Эндпоинт:** `POST https://api.comfy.org/v2/models/krea/krea-3`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    with Comfy() as client:
        result = client.models.run(
            "krea/krea-3",
            {
                "prompt": "A ceramic coffee mug on a clean studio background",
                "resolution": "1k",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("krea/krea-3", {
      prompt: "A ceramic coffee mug on a clean studio background",
      resolution: "1k",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/krea/krea-3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A ceramic coffee mug on a clean studio background\", \"resolution\": \"1k\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/krea/krea-3/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "krea/krea-3",
                {
                    "prompt": "A ceramic coffee mug on a clean studio background",
                    "resolution": "1k",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственная полезная нагрузка провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("krea/krea-3", {
      prompt: "A ceramic coffee mug on a clean studio background",
      resolution: "1k",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/krea/krea-3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A ceramic coffee mug on a clean studio background\", \"resolution\": \"1k\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/krea/krea-3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/krea/krea-3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

aspect_ratio

string

1:1, 4:5, 3:4, 2:3, 9:16, 5:4, 4:3, 3:2, 16:9 или 21:9. Используйте вместе с resolution; опустите для автоматического кадрирования.

image_urls

string[]

URL-адреса входных изображений, до 8. Более 8 элементов отклоняется ещё до любой загрузки (400 на /proxy/krea; проверка схемы Comfy Router сначала отвечает 422). image_url, возвращённый при загрузке изображения в POST /proxy/krea/assets (поле multipart-формы `file`), принимается всегда. Принимаются ли другие публичные https URL, зависит от окружения: там, где они не принимаются, любая ссылка, которая не является https URL на хосте app-uploads.krea.ai, отклоняется с 400 и сообщением ‘image_urls must be image_url values returned by POST /proxy/krea/assets’, поэтому вместо этого загрузите изображение; там, где они принимаются, любой публичный https URL изображения принимается, а URL, который сформирован неверно или не является https, отклоняется с 400 (URL, порт которого числовой, но вне диапазона, этой проверкой не отлавливается и может вместо этого завершиться ошибкой 502). В этом случае запрос, любой элемент image_urls которого не является ссылкой app-uploads.krea.ai (публичный https URL или base64 data: URI там, где они принимаются), также отклоняется с 400 ещё до любой загрузки, если только всё тело запроса не отправлено как application/json, а не multipart, является корректным UTF-8, имеет размер не более 25100288 байт и содержит только поля, объявленные этой схемой. Для корректно сформированного https URL в этом случае ссылка, которую вызывающая сторона может исправить, отклоняется с 400 с указанием её хоста: её хост не разрешается или не является публично доступным при проверке перед загрузкой, она перенаправляет больше разрешённого числа раз, на URL, который не является https, или на хост, который не является публично доступным, она возвращает 4xx, отличный от 408 или 429, она не является изображением, она является изображением в формате, который невозможно прочитать, её заголовок размера изображения не находится в первых 2 MiB, или ответ без объявленной длины или с chunked-кодированием заканчивается раньше её заголовка размера изображения. Любая другая ошибка при её загрузке завершается ошибкой 502 на POST /proxy/krea (Comfy Router отвечает на неё 500 internal_error): кратковременный сбой DNS, TLS или соединения, тайм-аут, статус 408, 429, 5xx или другой не-200 от источника, или хост, который прошёл ту проверку, но не разрешается или не является публично доступным, когда загрузка устанавливает соединение. Некоторые из них проходят при повторе (ошибка резолвера, тайм-аут, разорванное соединение, источник, отвечающий 5xx, 408 или 429, или хост, чей DNS-ответ переключается на непубличный адрес между проверкой хоста и соединением, что при повторе может как увенчаться успехом, так и дать 400 для непубличного хоста); другие завершаются одинаково каждый раз, например TLS-сертификат, которому загрузка не доверяет (самоподписанный, просроченный или для неверного имени хоста), или источник, отвечающий 2xx, отличным от 200, или 3xx, за которым загрузка не следует (таким как 204, 206, 300, 304 или 305, или 301, 302, 303, 307 или 308 без Location), поэтому если повтор завершается так же, загрузите изображение вместо этого. Запрос, поставленный в очередь через Comfy Router, не повторяет такую ошибку, когда любой из его image_urls не является ссылкой app-uploads.krea.ai, поэтому отправьте его повторно сами, если причина может исчезнуть. Там, где другие URL не принимаются, ссылка app-uploads.krea.ai, которая не является живой загрузкой, завершается ошибкой 5xx; там, где они принимаются, она отклоняется с 400, как и любая другая недоступная ссылка. Пока сервер ещё не определил, какой вариант действует, любой https URL, хост которого не является ссылкой app-uploads.krea.ai, публичный или нет, завершается ошибкой 503, которую безопасно повторять (запрос в очереди повторяется при ней автоматически). Ответ 400 для запроса в очереди содержит только общий detail invalid_input, поэтому он не показывает ни хост, ни приведённую выше формулировку, и очередь его не повторяет. Ответ 400 в очереди может прийти от любого поля, не только image_urls (например, неподдерживаемое разрешение или thinking_mode), поэтому сначала проверьте остальные поля. Если они корректны, загрузите каждое изображение в POST /proxy/krea/assets и отправьте повторно с этими значениями image_url и новым Idempotency-Key (или без него): повторное использование ключа с изменённым телом отклоняется с 409 invalid_input, что ничего не говорит об изображениях, а повторное использование его с тем же телом получает ответ 201 с исходным request_id и Idempotent-Replayed: true, поэтому новый запуск не начинается, а URL результата возвращает тот же 400 (URL статуса отвечает 200 с error_type invalid_input). Там, где другие публичные https URL принимаются, если эта повторная отправка тоже завершается 400, проблема в самом изображении (например, это неподдерживаемое изображение или его заголовок размера изображения не находится в первых 2 MiB). Там, где они не принимаются, то же загруженное изображение завершается ошибкой 5xx (500 internal_error на Comfy Router) вместо этого 400, и проблема по-прежнему в изображении, поэтому повторная загрузка его не поможет. Для поиска размера читаются только первые 2 MiB каждого изображения, поэтому изображение, информацию о размере которого невозможно прочитать в этом окне (например, JPEG с более чем 2 MiB встроенных метаданных или палитровый PNG, данные о прозрачности которого, а при их отсутствии начало его первого чанка данных изображения, находятся за пределами 2 MiB, например после более чем 2 MiB текстовых чанков или чанков цветового профиля), отклоняется с 400 и сообщением, что его заголовок размера изображения не находится в первых 2 MiB, независимо от того, загружено оно или нет; сохраните его заново без больших метаданных или сохраните палитровый PNG как непалитровый PNG. Отправляйте интернационализированный хост в его ASCII-форме (punycode); имя хоста с не-ASCII символами отклоняется как несуществующее. Опустите при работе в режиме текст в изображение.

model

string

berry (по умолчанию, качество) или jam (скорость).

negative_prompt

string

prompt

string

обязательно

Что генерировать. С image_urls это инструкция для редактирования; опишите, что должно измениться, а что остаться прежним.

regional_edit

boolean

Установите true для локального редактирования, при котором остальная часть изображения сохраняется. Требует модель berry и хотя бы одно изображение в image_urls.

resolution

string

обязательно

1k или 2k.

seed

integer

thinking_mode

string

fast (по умолчанию), high или ultra. Режимы high и ultra детальнее планируют сложные правки и работают дольше. Для ultra требуется разрешение 2k.

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/krea/krea-3/openapi.json`: тот же документ, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

completed_at

string (date-time)

обязательно

Формат: `date-time`

created_at

string (date-time)

обязательно

Формат: `date-time`

error

object

Заполняется, только когда статус `failed`. У отменённой задачи его нет.

error.code

string

обязательно

Причина, по которой задача не выполнена: content_policy, invalid_request, validation_failed, model_unavailable, insufficient_balance, timeout, auto_cancelled, provider_error, internal или node_app_node_failed. Неизвестный код следует трактовать как internal.

error.message

string

Необязательно. Текст произвольной формы от провайдера для provider_error и internal.

error.param

string

Параметр запроса, который нужно изменить. Присутствует при invalid_request и validation_failed.

job_id

string (uuid)

обязательно

Формат: `uuid`

result

object

обязательно

Завершённая генерация. Значение здесь не может быть null, в отличие от `KreaJob`: задача в терминальном состоянии, у которой `result` не содержит `urls`, возвращается как ошибка Comfy Router, поэтому ответ `200` всегда содержит его.

result.style_id

string

Устанавливается заданиями loraTraining, а не генерацией. Ответ `200` для этих моделей содержит `urls`.

result.urls

string (uri)[]

обязательно

Сгенерированные изображения в виде ссылок для скачивания. Хотя бы одно, поскольку задача в состоянии `completed` с пустым `urls` имеет статус `success_without_output` и никогда не попадает в этот документ.

status

string

обязательно

В этом документе всегда `completed`: это единственный статус, который Router сообщает как успех, а словарь Krea сопоставляется без нормализации регистра.Возможные значения: `completed`

## Примеры

### Входы
    
    
    {
      "prompt": "A ceramic coffee mug on a clean studio background",
      "resolution": "1k"
    }
    

### Выходы
    
    
    {
      "completed_at": "2027-01-01T00:00:37Z",
      "created_at": "2027-01-01T00:00:00Z",
      "job_id": "7f1c2e84-5b90-4a37-8d61-2c0f9ab4e153",
      "result": {
        "urls": [
          "https://example.invalid/krea/krea-2/generated.png"
        ]
      },
      "status": "completed"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/krea/krea-3/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/krea/krea-3/code)

[Krea 2](https://docs.comfy.org/ru/development/comfy-router/models/krea/krea-2/code)[LTX 2.5 Fast](https://docs.comfy.org/ru/development/comfy-router/models/ltx/ltx-2-5-fast/code)
