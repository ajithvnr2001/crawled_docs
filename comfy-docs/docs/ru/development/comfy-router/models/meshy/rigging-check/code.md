---
url: https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging-check/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Rigging Check \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:59.677600+00:00
---

# Использовать Rigging Check с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging-check/code/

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



Meshy

# Использовать Rigging Check с Comfy Router

Копировать страницуКопировать страницу

Вызов meshy/rigging-check через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `meshy/rigging-check` от Meshy, который предоставляет Comfy Router. **Вход:** 3D · **Выход:** Текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL — это тот же вызов напрямую по HTTP. **ID модели:** `meshy/rigging-check` **Эндпоинт:** `POST https://api.comfy.org/v2/models/meshy/rigging-check`

  * Дождаться результата

  * Поставить в очередь и забрать позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    with Comfy() as client:
        result = client.models.run(
            "meshy/rigging-check",
            {
                "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его для автоматических повторов.
    const { data } = await comfy.models.run("meshy/rigging-check", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/rigging-check \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/meshy/rigging-check/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/rigging-check",
                {
                    "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("meshy/rigging-check", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивать, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/meshy/rigging-check/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\"}"
    
    # 2. Опрос, пока статус не станет COMPLETED, с ожиданием Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/rigging-check/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с собственным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/meshy/rigging-check/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input_task_id

string

обязательно

ID успешно завершённой задачи Meshy, у которой есть изображение предварительного просмотра, например задачи Text to 3D, Image to 3D, Remesh или Retexture.

Схема получена из документа, который Router отдаёт по адресу `GET /v2/models/meshy/rigging-check/openapi.json`: по этому же документу проверяется вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

consumed_credits

integer

Кредиты Meshy, израсходованные на задачу. 1 для проверки, 0 для задачи с ошибкой. Null, если Meshy пока не может получить данные о списании.

created_at

integer

Метка времени создания задачи в миллисекундах.Format: `int64`

expires_at

integer

Метка времени истечения результата задачи в миллисекундах. Null, если задача не завершена.Format: `int64`

finished_at

integer

Метка времени завершения задачи в миллисекундах. Null, если задача не завершена.Format: `int64`

id

string

обязательно

Уникальный идентификатор задачи.

input

object

Входные данные задачи в том виде, в каком их возвращает Meshy.

output

object

Ответ Rigging Check. Null, пока задача не завершится успешно. URL-адресов файлов в нём нет.

output.animatable

boolean

Истина, если Animation API может анимировать модель с подготовленным скелетом. Никогда не бывает истиной, если riggable равно лжи.

output.animation_type

string

Тип тела, под который выполняется подготовка скелета и анимация, например biped, quadruped или other.

output.reasons

object[]

Почему модель нельзя подготовить к анимации или анимировать и как это исправить. Пусто, если riggable и animatable обе истинны.

output.reasons[].code

string

Код причины, например not_a_character, unsupported_body_type, multiple_subjects, has_base, not_standing, limbs_not_separated, facing_away или too_many_faces. Meshy может добавлять новые коды.

output.reasons[].message

string

Причина и способ её устранения.

output.riggable

boolean

Истина, если модель можно подготовить к анимации.

preceding_tasks

integer

Количество предшествующих задач. Имеет смысл, только когда статус PENDING.

progress

integer

Прогресс задачи. 0, если задача не начата, 100 при успешном завершении.

started_at

integer

Метка времени запуска задачи в миллисекундах. Null, если задача не запущена.Format: `int64`

status

string

обязательно

Возможные значения: `SUCCEEDED`

task_error

object

Причина ошибки задачи. Null, если статус не FAILED.

task_error.code

string

Код ошибки.

task_error.doc_url

string

Ссылка на документацию по ошибке.

task_error.message

string

Подробное сообщение об ошибке.

task_error.type

string

Тип ошибки.

type

string

Тип задачи, rig-check.

## Примеры

### Входы
    
    
    {
      "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07"
    }
    

### Выходы
    
    
    {
      "consumed_credits": 1,
      "created_at": 1796421600000,
      "expires_at": 1796680811000,
      "finished_at": 1796421611000,
      "id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e08",
      "output": {
        "animatable": true,
        "animation_type": "biped",
        "reasons": [],
        "riggable": true
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421602000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "rig-check"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/meshy/rigging-check/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/meshy/rigging-check/code)

[Remesh](https://docs.comfy.org/ru/development/comfy-router/models/meshy/remesh/code)[Rigging](https://docs.comfy.org/ru/development/comfy-router/models/meshy/rigging/code)
