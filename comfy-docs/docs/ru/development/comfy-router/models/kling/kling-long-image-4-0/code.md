---
url: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-long-image-4-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Kling Long Image 4.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:43.692145+00:00
---

# Использовать Kling Long Image 4.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-long-image-4-0/code/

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



Kling

# Использовать Kling Long Image 4.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов kling/kling-long-image-4.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `kling/kling-long-image-4.0`, предоставляемого Comfy Router от Kling. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL: это тот же вызов напрямую по HTTP. **ID модели:** `kling/kling-long-image-4.0` **Эндпоинт:** `POST https://api.comfy.org/v2/models/kling/kling-long-image-4.0`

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
            "kling/kling-long-image-4.0",
            {
                "contents": [
                    {
                        "text": "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
                        "type": "prompt",
                    },
                ],
                "settings": {
                    "resolution": "1k",
                    "skill": "webpage",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("kling/kling-long-image-4.0", {
      contents: [
        {
          text: "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
          type: "prompt",
        },
      ],
      settings: {
        resolution: "1k",
        skill: "webpage",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-long-image-4.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.\",\"type\":\"prompt\"}], \"settings\": {\"resolution\":\"1k\",\"skill\":\"webpage\"}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "kling/kling-long-image-4.0",
                {
                    "contents": [
                        {
                            "text": "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
                            "type": "prompt",
                        },
                    ],
                    "settings": {
                        "resolution": "1k",
                        "skill": "webpage",
                    },
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("kling/kling-long-image-4.0", {
      contents: [
        {
          text: "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
          type: "prompt",
        },
      ],
      settings: {
        resolution: "1k",
        skill: "webpage",
      },
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.\",\"type\":\"prompt\"}], \"settings\": {\"resolution\":\"1k\",\"skill\":\"webpage\"}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

contents

object[]

обязательно

Промпт и до 3 референсных изображений.

contents[].id

string

Идентификатор референса для этого входа, используется как @id в промпте. Должен быть уникальным в пределах задачи.

contents[].text

string

Текстовый промпт, когда type равен “prompt”. До 166 000 символов на английском или 71 000 символов на других языках. Референсные изображения указываются как @id.

contents[].type

string

обязательно

Тип входа. Требуется ровно один элемент “prompt”. Навык “webpage” принимает не более одного “style_refer_image” и не более одного “subject_refer_image”. Навык “ecommerce” принимает от 1 до 3 элементов “refer_image” (фотографии товара). Элементы не поддерживаются.Возможные значения: `prompt`, `refer_image`, `style_refer_image`, `subject_refer_image`

contents[].url

string

URL изображения или данные Base64, когда type является референсным изображением. Изображения в форматах .jpg, .jpeg или .png размером до 30 МБ, не менее 300 px по каждой стороне, с соотношением сторон от 2:5 до 5:2.

options

object

Общие параметры конфигурации, например настройки водяного знака. `options.callback_url` и `options.external_task_id` не поддерживаются в Kling 4.0; Comfy Router отклоняет запрос, в котором любой из них задан внутри `options`. `callback_url` или `external_task_id` верхнего уровня не входят в эту схему и удаляются до того, как запрос достигнет Kling.

options.watermark_info

object

Нужно ли одновременно генерировать результаты с водяным знаком. Пользовательские водяные знаки не поддерживаются. Явно указанный null считается отсутствующим, как и в проверке /proxy для Kling 4.0 и в самом Kling.

options.watermark_info.enabled

boolean

true означает генерировать результат с водяным знаком, false означает не генерировать. По умолчанию false.

settings

object

обязательно

Параметры вывода, такие как навык, разрешение и длина страницы.

settings.length

string

Длина страницы для навыка “ecommerce”: одно из значений “short”, “medium” или “long”. По умолчанию “medium”. Игнорируется для “webpage”.Возможные значения: `short`, `medium`, `long`

settings.resolution

string

Разрешение вывода. Одно из значений “1k” или “2k”. По умолчанию “1k”.Возможные значения: `1k`, `2k`

settings.skill

string

обязательно

Одно из значений: “webpage” (дизайн веб-страницы) или “ecommerce” (страница с подробным описанием товара для интернет-магазина). Обязательно.Возможные значения: `webpage`, `ecommerce`

Сгенерировано из схемы, которую Router отдаёт по адресу `GET /v2/models/kling/kling-long-image-4.0/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

code

integer

Код ошибки. 0 означает успех.

data

object[]

Задачи, соответствующие запросу.

data[].create_time

integer

Время создания задачи. Unix-временная метка в миллисекундах.Формат: `int64`

data[].external_id

string

Пользовательский ID этой задачи, если он задан.

data[].id

string

ID задачи.

data[].message

string

Информация о статусе задачи; при сбое задачи показывает причину сбоя.

data[].outputs

object[]

Сгенерированные выходы для задачи.

data[].outputs[].duration

string

Длительность сгенерированного видео в секундах.

data[].outputs[].group_id

string

Маркер группировки, присутствует только для сгруппированных изображений.

data[].outputs[].id

string

ID выхода, сгенерированный системой.

data[].outputs[].mp3_duration

string

Длительность сгенерированного аудио MP3 в секундах.

data[].outputs[].mp3_url

string

URL MP3 сгенерированного аудио (защищено от хотлинкинга).

data[].outputs[].name

string

Название сгенерированного материала.

data[].outputs[].owned_by

string

Источник материала. “kling” обозначает официальную библиотеку; числа представляют собой ID создателей.

data[].outputs[].status

string

Статус материала. Одно из значений: “succeeded” или “deleted”.

data[].outputs[].type

string

Тип содержимого выхода. Одно из значений: “video”, “image”, “audio”, “voice” или “element”.

data[].outputs[].url

string

URL сгенерированного результата (защищено от хотлинкинга). Очищается через 30 дней.

data[].outputs[].watermark_url

string

URL результата с водяным знаком (защищено от хотлинкинга).

data[].outputs[].wav_duration

string

Длительность сгенерированного аудио WAV в секундах.

data[].outputs[].wav_url

string

URL WAV сгенерированного аудио (защищено от хотлинкинга).

data[].status

string

Статус задачи. Одно из значений: “submitted”, “processing”, “succeeded” или “failed”.

data[].update_time

integer

Время обновления задачи. Unix-временная метка в миллисекундах.Формат: `int64`

message

string

Сообщение об ошибке.

request_id

string

ID запроса, сгенерированный системой.

## Примеры

### Входы
    
    
    {
      "contents": [
        {
          "text": "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
          "type": "prompt"
        }
      ],
      "settings": {
        "resolution": "1k",
        "skill": "webpage"
      }
    }
    

### Выходы
    
    
    {
      "code": 0,
      "data": [
        {
          "create_time": 1798761600000,
          "id": "kling-v2-task-7c8d9e0f1a2b",
          "message": "",
          "outputs": [
            {
              "duration": "5",
              "id": "kling-v2-output-2b1a0f9e8d7c",
              "type": "video",
              "url": "https://example.invalid/kling/v2/generated.mp4"
            }
          ],
          "status": "succeeded",
          "update_time": 1798761820000
        }
      ],
      "message": "SUCCEED",
      "request_id": "3d7e5c91-0b42-4f68-9a13-8e2c6d4b0a75"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/kling/kling-long-image-4-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/kling/kling-long-image-4-0/code)

[Kling Image O1](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-image-o1/code)[Kling V2.5 Turbo](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v2-5-turbo/code)
