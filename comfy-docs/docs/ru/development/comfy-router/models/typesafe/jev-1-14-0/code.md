---
url: https://docs.comfy.org/ru/development/comfy-router/models/typesafe/jev-1-14-0/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Jev 1.14.0 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:00.271969+00:00
---

# Использовать Jev 1.14.0 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/typesafe/jev-1-14-0/code/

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



Typesafe

# Использовать Jev 1.14.0 с Comfy Router

Копировать страницуКопировать страницу

Вызов typesafe/jev-1.14.0 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочная информация по API для `typesafe/jev-1.14.0`, предоставляется Comfy Router от Typesafe. **Вход:** текст, изображение · **Выход:** текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `typesafe/jev-1.14.0` **Конечная точка:** `POST https://api.comfy.org/v2/models/typesafe/jev-1.14.0`

  * Дождаться результата

  * Поставить в очередь и получить результат позже




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    with Comfy() as client:
        result = client.models.run(
            "typesafe/jev-1.14.0",
            {
                "questions": {
                    "department": {
                        "criteria": {
                            "billing": "Payments, invoicing, refunds",
                            "technical": "Bugs, outages, integrations",
                        },
                        "instructions": "Which team should handle this?",
                        "type": "choice",
                    },
                    "is_urgent": {
                        "instructions": "Does this convey urgency?",
                        "type": "noul",
                    },
                },
                "state": "Help! My payouts have been failing for 3 days.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("typesafe/jev-1.14.0", {
      questions: {
        department: {
          criteria: {
            billing: "Payments, invoicing, refunds",
            technical: "Bugs, outages, integrations",
          },
          instructions: "Which team should handle this?",
          type: "choice",
        },
        is_urgent: {
          instructions: "Does this convey urgency?",
          type: "noul",
        },
      },
      state: "Help! My payouts have been failing for 3 days.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/typesafe/jev-1.14.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"questions\": {\"department\":{\"criteria\":{\"billing\":\"Payments, invoicing, refunds\",\"technical\":\"Bugs, outages, integrations\"},\"instructions\":\"Which team should handle this?\",\"type\":\"choice\"},\"is_urgent\":{\"instructions\":\"Does this convey urgency?\",\"type\":\"noul\"}}, \"state\": \"Help! My payouts have been failing for 3 days.\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/typesafe/jev-1.14.0/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирают, когда он готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "typesafe/jev-1.14.0",
                {
                    "questions": {
                        "department": {
                            "criteria": {
                                "billing": "Payments, invoicing, refunds",
                                "technical": "Bugs, outages, integrations",
                            },
                            "instructions": "Which team should handle this?",
                            "type": "choice",
                        },
                        "is_urgent": {
                            "instructions": "Does this convey urgency?",
                            "type": "noul",
                        },
                    },
                    "state": "Help! My payouts have been failing for 3 days.",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, возбуждает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("typesafe/jev-1.14.0", {
      questions: {
        department: {
          criteria: {
            billing: "Payments, invoicing, refunds",
            technical: "Bugs, outages, integrations",
          },
          instructions: "Which team should handle this?",
          type: "choice",
        },
        is_urgent: {
          instructions: "Does this convey urgency?",
          type: "noul",
        },
      },
      state: "Help! My payouts have been failing for 3 days.",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выжидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // То же значение, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/typesafe/jev-1.14.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"questions\": {\"department\":{\"criteria\":{\"billing\":\"Payments, invoicing, refunds\",\"technical\":\"Bugs, outages, integrations\"},\"instructions\":\"Which team should handle this?\",\"type\":\"choice\"},\"is_urgent\":{\"instructions\":\"Does this convey urgency?\",\"type\":\"noul\"}}, \"state\": \"Help! My payouts have been failing for 3 days.\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выжидая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/typesafe/jev-1.14.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/typesafe/jev-1.14.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

assets

object

Изображения в запросе, с ключами по строке-ссылке. Каждая ссылка должна встречаться где-то в `state`, `instructions` или `criteria`. Каждое изображение — неподвижный PNG или JPEG размером от 280 до 1568 пикселей по каждой стороне и не более 16 MiB после декодирования; TypeSafe отклоняет вызов, превышающий 32 MiB в сумме.

model

string

Закреплённая версия Jev. Необязательно: Router заполняет её из идентификатора модели в пути. Псевдонимы `jev-latest` и `jev-preview` не принимаются.

questions

object

обязательно

Вопросы, на которые нужно ответить, с ключами по выбранному вами id. Ответ на каждый возвращается под тем же id.

state

object

обязательно

Содержимое для оценки: строка или структурированные данные (объект или массив) глубиной до 64 уровней. Любая ссылка на ассет в нём заменяется этим изображением.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/typesafe/jev-1.14.0/openapi.json`: это тот же документ, по которому он проверяет вызов, прежде чем запрос дойдёт до провайдера.

### Выходы

answers

object

обязательно

Один ответ на каждый вопрос, с ключами по отправленным вами id вопросов.

model

string

обязательно

Версия Jev, которая ответила, например `jev-1.14.0`.

usage

object

Использование токенов для запроса.

usage.input_tokens

integer

Входные токены, включая каждое изображение в запросе.

usage.output_tokens

integer

Выходные токены.

## Примеры

### Входы
    
    
    {
      "questions": {
        "department": {
          "criteria": {
            "billing": "Payments, invoicing, refunds",
            "technical": "Bugs, outages, integrations"
          },
          "instructions": "Which team should handle this?",
          "type": "choice"
        },
        "is_urgent": {
          "instructions": "Does this convey urgency?",
          "type": "noul"
        }
      },
      "state": "Help! My payouts have been failing for 3 days."
    }
    

### Выходы
    
    
    {
      "answers": {
        "is_urgent": {
          "noul": 0.95,
          "type": "noul"
        },
        "mug": {
          "box": {
            "bottom": 0.82,
            "left": 0.44,
            "right": 0.84,
            "top": 0.25
          },
          "confidence": 0.92,
          "type": "box"
        }
      },
      "model": "jev-1.14.0",
      "usage": {
        "input_tokens": 290,
        "output_tokens": 21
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/typesafe/jev-1-14-0/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/typesafe/jev-1-14-0/code)

[Jev 1.13.0](https://docs.comfy.org/ru/development/comfy-router/models/typesafe/jev-1-13-0/code)[Clean Audio Video](https://docs.comfy.org/ru/development/comfy-router/models/veed/clean-audio-video/code)
