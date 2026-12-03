---
url: https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2-5-flare/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c GPT Image 2.5 Flare \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:50.357929+00:00
---

# Использовать GPT Image 2.5 Flare с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2-5-flare/code/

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



OpenAI

# Использовать GPT Image 2.5 Flare с Comfy Router

Копировать страницуКопировать страницу

Вызов openai/gpt-image-2.5-flare через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `openai/gpt-image-2.5-flare`, который предоставляет Comfy Router от OpenAI. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL — это тот же вызов напрямую по HTTP. **ID модели:** `openai/gpt-image-2.5-flare` **Эндпоинт:** `POST https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare`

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
            "openai/gpt-image-2.5-flare",
            {
                "prompt": "a rocketship on a launchpad",
                "quality": "low",
                "size": "1024x1024",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("openai/gpt-image-2.5-flare", {
      prompt: "a rocketship on a launchpad",
      quality: "low",
      size: "1024x1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a rocketship on a launchpad\", \"quality\": \"low\", \"size\": \"1024x1024\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "openai/gpt-image-2.5-flare",
                {
                    "prompt": "a rocketship on a launchpad",
                    "quality": "low",
                    "size": "1024x1024",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, которое возвращает models.run().
            # Запрос, завершившийся ошибкой или отменённый, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("openai/gpt-image-2.5-flare", {
      prompt: "a rocketship on a launchpad",
      quality: "low",
      size: "1024x1024",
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
    curl https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a rocketship on a launchpad\", \"quality\": \"low\", \"size\": \"1024x1024\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Провайдеры, обслуживающие модель

Эта модель обслуживается напрямую через Comfy Router, если в запросе не указан другой провайдер. Перечисленные ниже провайдеры также обслуживают её на том же эндпоинте и с тем же ID модели, а выбор выполняется параметром запроса `model_provider`.

  * **Comfy** (по умолчанию): `POST https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare`
  * **fal** под именем `fal/fal-gpt-image-2.5-flare`: `POST https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare?model_provider=fal`
  * **MiniMax** под именем `minimax/minimax-gpt-image-2.5-flare`: `POST https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare?model_provider=minimax`
  * **Runware** под именем `runware/runware-gpt-image-2.5-flare`: `POST https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare?model_provider=runware`
  * **WaveSpeed** под именем `wavespeed/wavespeed-gpt-image-2.5-flare`: `POST https://api.comfy.org/v2/models/openai/gpt-image-2.5-flare?model_provider=wavespeed`

`strict_mode` по умолчанию имеет значение false, поэтому Comfy Router переводит нативное тело запроса, описанное на этой странице, в собственную схему провайдера и переводит ответ обратно. См. [`model_provider`, `strict_mode` и `fallback_provider`](https://docs.comfy.org/ru/development/comfy-router/reference#post-v2modelsprovidermodel) в справочнике API, а также раздел [Провайдеры, обслуживающие модель](https://docs.comfy.org/ru/development/comfy-router/providers) для всех моделей, маршрутизируемых таким образом.

## Схема

### Входы

background

string

Прозрачность фона. `auto` позволяет модели выбрать самостоятельно.Возможные значения: `transparent`, `opaque`, `auto`

image

string | string[]

Исходное изображение (или изображения) для редактирования. НАЛИЧИЕ ЭТОГО ПОЛЯ ВЫБИРАЕТ ОПЕРАЦИЮ РЕДАКТИРОВАНИЯ: полностью опустите его для генерации текст в изображение. Опубликованный пример модели это вызов ГЕНЕРАЦИИ, в котором это поле опущено. Добавление `image` составляет всю разницу между двумя режимами: тот же эндпоинт, тот же id модели, за тем исключением, что промпт редактирования описывает ИЗМЕНЕНИЕ, которое вы хотите, а не сцену, поэтому тело запроса редактирования ниже выглядит иначе, чем пример генерации, хотя структурно новым является только это поле. Его можно скопировать ровно как напечатано: `{"prompt": "give the rocketship rainbow coloring", "image": ["data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg=="], "size": "1024x1024"}` — полезная нагрузка это полноценный PNG 1x1, а не сокращение, и это тело закреплено как принятый случай в собственных тестах валидации запросов Router. Подставьте байты своего изображения. Принимает одно изображение или массив из них; gpt-image-1 и более поздние принимают до 16, и Router проверяет это по данной схеме перед отправкой.

mask

string

Одно изображение: либо https-URL, который Router загружает от имени вызывающей стороны, либо URI `data:image/<format>;base64,<payload>` с байтами внутри. Принимаемые типы изображений: png, webp и jpeg, и этот набор ПРОВЕРЯЕТСЯ на этапе разрешения, а не оставляется провайдеру: svg, gif, avif или tiff отклоняется здесь, с указанием отправленного вами изображения, вместо того чтобы стать ошибкой партнёра через два шага от причины. Предпочитайте форму с URL. Полезная нагрузка base64 увеличивается примерно в 4/3, а всё тело запроса ограничено 100 MiB, поэтому встроенная форма упирается в потолок около 75 MB исходного изображения; URL полностью обходит это. Ограничения на медиа для одного изображения и одного запроса, указанные в конце этого описания, строже ограничения тела запроса, поэтому для изображения любого реального размера именно они встретятся первыми. URL ДОЛЖЕН РАЗРЕШАТЬСЯ БЕЗ ВАШИХ УЧЁТНЫХ ДАННЫХ. Router загружает его на сервере и не отправляет учётные данные вызывающей стороны с запросом, поэтому поддерживаемая форма это presigned URL, то есть URL, подпись которого находится в строке запроса. Аутентифицированный эндпоинт, такой как `/api/assets/{id}/content`, отвечает Router кодом 401 вместо изображения; запросите этот URL сами и передайте подписанный URL, на который он перенаправляет. ЗАГРУЗКА ОГРАНИЧЕНА ИМЕНОВАННЫМ НАБОРОМ ХОСТОВ, а не открытым интернетом, и один и тот же список повторно применяется к каждому шагу перенаправления, а также к отправляемому вами URL: поэтому URL на любом другом хосте или URL, который перенаправляет за пределы списка, отклоняется до обращения к какому-либо провайдеру. Сегодня этот список это только собственная доставка ассетов Comfy: подписанный URL `storage.googleapis.com` в бакете ассетов Comfy, то есть та форма, на которую перенаправляет `/api/assets/{id}/content`. Партнёрский CDN или обычный https-хост в список НЕ входят. ДВА РАСШИРЕНИЯ СЕЙЧАС ВНЕДРЯЮТСЯ, И ОБА ПО УМОЛЧАНИЮ ВЫКЛЮЧЕНЫ. Они поставляются за ОДНИМ переключателем и включаются вместе, поэтому считайте всё нижеизложенное предстоящим, а не тем, на что уже можно опираться в разработке: спросите, прежде чем полагаться на любое из них. ПЕРВОЕ это бакет, в который `POST /customers/storage` подписывает вашу загрузку. Пока внедрение не дойдёт до вашей среды, URL загрузки из этого эндпоинта отклоняется здесь, хотя бакет принадлежит Comfy и хост тот же самый: поэтому схема «загрузить в Comfy, затем передать URL» пока НЕ работает, а работающая форма это подписанный URL, на который перенаправляет `/api/assets/{id}/content`. ВТОРОЕ ВКЛЮЧАЕТСЯ ДЛЯ КАЖДОЙ УЧЁТНОЙ ЗАПИСИ ОТДЕЛЬНО, а не для всех сразу, потому что бакет за этими хостами ваш, а не наш: даже когда переключатель выше включён, учётная запись, для которой не включены входящие сторонние медиа, получает отказ, и ей сообщают именно это, а не то, что хост не поддерживается. Попросите своего контактного представителя Comfy включить это для вашей учётной записи. Дополнительно это допускает следующие хосты сторонних объектных хранилищ, где бакет ваш и Router не заявляет на него прав владения: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` и `s3.<region>.amazonaws.com`, в форме path-style или с префиксом `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) и Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, включая эндпоинт `oss-accelerate`). Это именно эндпоинты объектных хранилищ: эндпоинт общего назначения в том же домене провайдера, например триггер Alibaba Function Compute, в список не входит и отклоняется. СОПОСТАВЛЯЕТСЯ ФОРМА ИМЕНИ ХОСТА, А НЕ ПРОВАЙДЕР, поэтому упоминание провайдера выше НЕ означает, что принимается любой URL, который этот провайдер может выдать, и о трёх близких случаях стоит сказать прямо, потому что вызывающая сторона вполне может прийти с каждым из них. ПОЛЬЗОВАТЕЛЬСКИЙ ДОМЕН R2 (`cdn.example.com`) НЕ принимается: Cloudflare описывает `pub-<hash>.r2.dev` как отладочное имя хоста с ограничением частоты и направляет продакшен-трафик вместо него на пользовательский домен, но пользовательский домен не содержит в своём имени хоста ничего, что идентифицировало бы его как R2, поэтому Router не может отличить его от любого другого хоста и отклоняет: подпишите эндпоинт `<account>.r2.cloudflarestorage.com` или используйте форму `pub-<hash>.r2.dev`. Эндпоинт IPv6 dualstack для S3 (`s3.dualstack.<region>.amazonaws.com`) также не принимается; используйте обычный региональный эндпоинт. Как и альтернативная зона DNS Azure Blob (`<account>.z<N>.blob.storage.azure.net`); используйте `<account>.blob.core.windows.net`. В отказе, который вы получите, перечислены эти же формы, так что вам не нужно заходить сюда, чтобы их прочитать.Плейсхолдеры `<account>` и `pub-<hash>` выше показывают форму, с которой вы обычно придёте; это не ограничение глубины. Сопоставление идёт по суффиксу домена объектного хранилища, поэтому более глубокое имя в том же пространстве имён (`a.b.pub-<hash>.r2.dev`) тоже принимается. Что этим НЕ расширяется, так это само пространство имён: суффикс всё равно должен быть одним из перечисленных. Пример ниже показывает только форму: реальное значение также несёт параметры запроса подписи, которые здесь намеренно опущены, потому что опубликованный пример остаётся в спецификации навсегда, а настоящая подпись это и утёкшие учётные данные, и ссылка, которая перестаёт работать. Каждое изображение ограничено 25 MiB, а изображения одного запроса: 64 MiB в сумме. Единственное исключение это ideogram/ideogram-4-5 Precise Edit (вызов, который отправляет `image`), где доступен `context_window`: там каждое изображение может быть до 50 MB (50,000,000 байт) и 67,108,864 пикселей, а изображения одного запроса: до 128 MiB в сумме.

model

string

Модель gpt-image для запуска. Router подставляет id адресуемой модели, поэтому вызывающая сторона, обращающаяся к /v2/models/openai/gpt-image-2, не отправляет это.

moderation

string

Настройка модерации содержимогоВозможные значения: `low`, `auto`

n

integer

Количество изображений для генерации (1-10).Диапазон: от `1` до `10`

output_compression

integer

Уровень сжатия для JPEG или WebP (0-100)Диапазон: от `0` до `100`

output_format

string

Формат выходного изображенияВозможные значения: `png`, `webp`, `jpeg`

partial_images

integer

Имеет смысл только вместе с живым потоком, который эта поверхность обслуживать не может: `stream` приводится к `false`, даже если вы его отправляете. При генерации любое значение, кроме `0` или `null`, отклоняется с 400, независимо от того, отправляет ли запрос также `stream: true`; в запросе с `image` поле отбрасывается, а не пересылается. Опустите его.Диапазон: от `0` до `3`

prompt

string

обязательно

Текстовое описание изображения для генерации или правки, которую нужно внести в `image`.

quality

string

Качество сгенерированного или отредактированного изображения. `xhigh` и `max` это два уровня, для которых были добавлены gpt-image-2.5-flare и gpt-image-2.5-sunburst; `standard` и `hd` это написания эпохи dall-e, которые не читает ни одна допущенная модель.Возможные значения: `auto`, `low`, `medium`, `high`, `xhigh`, `max`, `standard`, `hd`

size

string

Размер изображения (например, 1024x1024, 1536x1024, auto)

stream

boolean

Объявлено, чтобы вызывающая сторона, которая его отправляет, не получала отказ, но НЕ ДЕЙСТВУЕТ на этой поверхности: Router ПРИВОДИТ его к `false` перед диспетчеризацией, потому что он захватывает ответ провайдера, а не ретранслирует `text/event-stream` (в запросе с `image` поле вместо этого отбрасывается, так как правка перекодируется без него). Ни одна поверхность Comfy не обслуживает потоковую передачу частичных изображений gpt-image: вход v1 `POST /proxy/openai/images/generations` отклоняет `stream: true` с 400 и никогда не пересылает запрос выше по потоку, поэтому опустите поле и читайте завершённый ответ как одно JSON-тело. Поскольку поток так и не открывается, ограничение OpenAI на сочетание `stream: true` с `n` больше 1 здесь не применяется; `n` пересылается как отправлено.

user

string

Уникальный идентификатор для мониторинга конечных пользователей

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/openai/gpt-image-2.5-flare/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

data

object[]

data[].b64_json

string

Изображение в кодировке Base64

data[].revised_prompt

string

Переработанный промпт

data[].url

string

URL изображения

usage

object

usage.input_tokens

integer

usage.input_tokens_details

object

usage.input_tokens_details.image_tokens

integer

usage.input_tokens_details.text_tokens

integer

usage.output_tokens

integer

usage.output_tokens_details

object

usage.output_tokens_details.image_tokens

integer

usage.output_tokens_details.text_tokens

integer

usage.total_tokens

integer

background

string

Каким получился фон сгенерированного изображения: `opaque` или `transparent`, как это определил OpenAI для данной генерации. Параметр запроса по умолчанию равен `auto`, поэтому именно здесь вызывающий код, который его не закрепил, узнаёт, какой вариант был получен.

created

integer

Unix-время в секундах, когда генерация завершилась. Это единственный участник, который OpenAI объявляет как REQUIRED в ответе генерации изображения, поэтому он присутствует всегда, когда производителем является OpenAI; ответ, обслуживаемый fal, minimax, wavespeed или runware для любого из id с альтернативным бэкендом, полностью его опускает, как и остальные четыре участника с разрешёнными параметрами. Объявлен как `int64`, потому что текущее значение эпохи достаточно близко к 2^31, и неформатированный `integer` создаёт 32-битное поле во многих генераторах SDK.Формат: `int64`

output_format

string

Кодировка байтов в `data[].b64_json`: `png`, `webp` или `jpeg`. Это формат, в котором OpenAI фактически закодировал изображение: он совпадает с `output_format` запроса, если тот был передан, и равен `png`, если не был, поэтому декодер может ориентироваться на него, а не выводить формат из запроса заново.

quality

string

Уровень качества, на котором фактически выполнялась генерация: OpenAI сообщает один из `low`, `medium`, `high`, `xhigh` или `max`. Это РАЗРЕШЁННЫЙ уровень, а не эхо запроса, собственный `quality` которого по умолчанию равен `auto`.

size

string

Размеры в пикселях, на которых фактически выполнялась генерация, в виде `<width>x<height>`. Это РАЗРЕШЁННЫЙ размер: `size` запроса по умолчанию равен `auto` и явно допускает `auto`, поэтому только здесь сообщаются фактически использованные размеры.

## Примеры

### Вход
    
    
    {
      "prompt": "a rocketship on a launchpad",
      "quality": "low",
      "size": "1024x1024"
    }
    

### Выход
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "b64_json": "PGJhc2U2ND4="
        }
      ],
      "usage": {
        "input_tokens": 12,
        "input_tokens_details": {
          "image_tokens": 0,
          "text_tokens": 12
        },
        "output_tokens": 1056,
        "total_tokens": 1068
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/openai/gpt-image-2-5-flare/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/openai/gpt-image-2-5-flare/code)

[GPT Image 1.5](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-1-5/code)[GPT Image 2.5 Sunburst](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2-5-sunburst/code)
