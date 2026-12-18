---
url: https://docs.comfy.org/ru/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Gemini Decision 2 \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:52.603122+00:00
---

# Использовать Gemini Decision 2 с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/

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



Gemini Decisions

# Использовать Gemini Decision 2 с Comfy Router

Копировать страницуКопировать страницу

Вызов gemini-decisions/gemini-decision-2 через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `gemini-decisions/gemini-decision-2`, предоставляемой Comfy Router от Gemini Decisions. **Вход:** Текст, Изображение, Аудио, Видео · **Выход:** Текст

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `gemini-decisions/gemini-decision-2` **Эндпоинт:** `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2`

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
            "gemini-decisions/gemini-decision-2",
            {
                "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                "questions": {
                    "area": {
                        "criteria": {
                            "billing": "Payments, credits or invoices",
                            "export": "Rendering or exporting files",
                        },
                        "instructions": "Which product area is affected?",
                        "type": "choice",
                    },
                    "blocked": {
                        "instructions": "Is the customer unable to complete their work without a workaround?",
                        "type": "noul",
                    },
                    "impact": {
                        "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                        "instructions": "How much does this issue affect the customer's work?",
                        "type": "score",
                    },
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "gemini-decisions/gemini-decision-2",
                {
                    "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                    "questions": {
                        "area": {
                            "criteria": {
                                "billing": "Payments, credits or invoices",
                                "export": "Rendering or exporting files",
                            },
                            "instructions": "Which product area is affected?",
                            "type": "choice",
                        },
                        "blocked": {
                            "instructions": "Is the customer unable to complete their work without a workaround?",
                            "type": "noul",
                        },
                        "impact": {
                            "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                            "instructions": "How much does this issue affect the customer's work?",
                            "type": "score",
                        },
                    },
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
    const handle = await comfy.models.submit("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
      },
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
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

input

object

обязательно

Общий вход. Строка, один блок содержимого или массив блоков содержимого (текст, изображение, аудио, видео, документ).

model

string

Имя модели: ‘gemini-decision-1’ или ‘gemini-decision-2’. В маршруте Comfy Router оно передаётся из пути и может быть опущено; Comfy Router обслуживает только gemini-decision-2.

questions

object

обязательно

1-1,000 именованных вопросов. Каждый ключ становится соответствующим ключом в ответах

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/gemini-decisions/gemini-decision-2/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

answers

object

По одному ответу на каждый вопрос, где ключом служит имя вопроса

usage

object

Использование токенов в запросе решения

usage.input_tokens_by_modality

object[]

Количество токенов для одной модальности.

usage.input_tokens_by_modality[].modality

string

Одно из значений: `text`, `image`, `audio`, `video`, `document`.

usage.input_tokens_by_modality[].tokens

integer

usage.total_input_tokens

integer

Входные токены, прочитанные для этого запроса: общий вход один раз плюс каждый вопрос. Оплата за каждый входной токенФормат: `int64`

usage.total_output_tokens

integer

Всегда 0Формат: `int64`

usage.total_tokens

integer

Формат: `int64`

## Примеры

### Входы
    
    
    {
      "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
      "questions": {
        "area": {
          "criteria": {
            "billing": "Payments, credits or invoices",
            "export": "Rendering or exporting files"
          },
          "instructions": "Which product area is affected?",
          "type": "choice"
        },
        "blocked": {
          "instructions": "Is the customer unable to complete their work without a workaround?",
          "type": "noul"
        },
        "impact": {
          "criteria": [
            "Cosmetic issue",
            "Work is slower, but a workaround exists",
            "Work cannot continue"
          ],
          "instructions": "How much does this issue affect the customer's work?",
          "type": "score"
        }
      }
    }
    

### Выходы
    
    
    {
      "answers": {
        "area": {
          "choice": "export",
          "confidence": 0.86,
          "probabilities": {
            "billing": 0.07,
            "export": 0.93
          },
          "type": "choice"
        },
        "blocked": {
          "confidence": 0.94,
          "noul": 0.97,
          "type": "noul"
        }
      },
      "usage": {
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 182
          }
        ],
        "total_input_tokens": 182,
        "total_output_tokens": 0,
        "total_tokens": 182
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

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/gemini-decisions/gemini-decision-2/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/gemini-decisions/gemini-decision-2/code)

[AI Skin Enhancer Flexible](https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-skin-enhancer-flexible/code)[Gemini Omni 1.1 Flash](https://docs.comfy.org/ru/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code)
