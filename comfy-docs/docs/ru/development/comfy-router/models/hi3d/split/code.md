---
url: https://docs.comfy.org/ru/development/comfy-router/models/hi3d/split/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Split \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:36.879253+00:00
---

# Использовать Split с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/hi3d/split/code/

## На этой странице

Наверх

  * Быстрый старт
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Вход
    * Выход
  * Перед публикацией



Hi3d

# Использовать Split с Comfy Router

Копировать страницуКопировать страницу

Вызывайте hi3d/split через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `hi3d/split`, предоставляемый Comfy Router от Hi3d. **Вход:** 3D · **Выход:** 3D

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/hi3d/split/requests` и опрашивайте результат, как это делают примеры ниже. Синхронный маршрут (`POST /v2/models/hi3d/split`) отвечает `403` / `not_enabled`. В разделе [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описаны статус, отмена и получение результата.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через необработанный HTTP. **ID модели:** `hi3d/split` **Эндпоинт:** `POST https://api.comfy.org/v2/models/hi3d/split/requests` Router отвечает `201` с `request_id`, как только запуск принят, а результат собирается, когда он готов, из этого или любого другого процесса.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "hi3d/split",
                {
                    "format": "2",
                    "mesh_url": "https://example.invalid/hi3d/figure.glb",
                    "model": "character",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызовет здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его для автоматических повторов.
    const handle = await comfy.models.submit("hi3d/split", {
      format: "2",
      mesh_url: "https://example.invalid/hi3d/figure.glb",
      model: "character",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, завершившийся ошибкой или отменённый, отклонится здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/hi3d/split/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"format\": \"2\", \"mesh_url\": \"https://example.invalid/hi3d/figure.glb\", \"model\": \"character\"}"
    
    # 2. Опрашивайте до статуса COMPLETED, ожидая Retry-After секунд, указанных в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/hi3d/split/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/hi3d/split/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

format

string

Формат вывода. 1: obj (по умолчанию), 2: glb, 3: stl, 4: fbx, 5: usdz, 6: 3mf.Возможные значения: `1`, `2`, `3`, `4`, `5`, `6`

joint

string

Тип суставов при разделении персонажа.

level

string

Уровень разделения для общего режима.Возможные значения: `low`, `medium`, `high`

merge

string

yes объединяет суставы, no оставляет их раздельно.Возможные значения: `yes`, `no`

mesh_url

string

обязательно

Публичный http(s) URL модели для разделения (GLB, STL или OBJ).

model

string

по умолчанию:"\"character\""

Модель разделения. Обе тарифицируются одинаково. По умолчанию: character.Возможные значения: `character`, `general`

part

string

Раскладка частей при разделении персонажа.

Сгенерировано по схеме, которую Router предоставляет по адресу `GET /v2/models/hi3d/split/openapi.json`; это тот же документ, по которому он проверяет вызов перед тем, как запрос достигает провайдера.

### Выходы

code

integer

Код результата Hi3D. 200 означает успех.

data

object

data.cover_url

string

URL предварительного просмотра изображения. Действителен в течение одного часа.

data.credits_consumed

number

Кредиты Hi3D, использованные задачей.Формат: `double`

data.id

string

Идентификатор результата.

data.state

string

Состояния: created, queueing, processing, success или failed.

data.task_id

string

data.url

string

URL файла результата. Действителен в течение одного часа.

msg

string

## Примеры

### Вход
    
    
    {
      "format": "2",
      "mesh_url": "https://example.invalid/hi3d/figure.glb",
      "model": "character"
    }
    

### Выход
    
    
    {
      "code": 200,
      "data": {
        "cover_url": "https://example.invalid/hi3d/cover.png",
        "id": "1001",
        "state": "success",
        "task_id": "8f2c1d0e-4b6a-4c55-9a77-1f0e2d3c4b5a",
        "url": "https://example.invalid/hi3d/output.glb"
      },
      "msg": "success"
    }
    

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/hi3d/split/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/hi3d/split/code)

[Relief](https://docs.comfy.org/ru/development/comfy-router/models/hi3d/relief/code)[Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/ru/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)
