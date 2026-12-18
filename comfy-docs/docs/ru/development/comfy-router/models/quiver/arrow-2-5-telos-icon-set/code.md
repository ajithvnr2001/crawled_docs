---
url: https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Arrow 2.5 Telos Icon Set \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:53.748721+00:00
---

# Использовать Arrow 2.5 Telos Icon Set с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code/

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



Quiver

# Использовать Arrow 2.5 Telos Icon Set с Comfy Router

Копировать страницуКопировать страницу

Вызов quiver/arrow-2.5-telos-icon-set через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `quiver/arrow-2.5-telos-icon-set`, предоставляемой Comfy Router от Quiver. **Вход:** Текст, Изображение · **Выход:** Изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты кода на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов через обычный HTTP. **ID модели:** `quiver/arrow-2.5-telos-icon-set` **Эндпоинт:** `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set`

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
            "quiver/arrow-2.5-telos-icon-set",
            {
                "style": {
                    "prompt": "Rounded line icons with a 2 px stroke.",
                },
                "subjects": [
                    {
                        "text": "charging station",
                    },
                    {
                        "text": "solar panel",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных окружения.
    // SDK автоматически создает ключ идемпотентности и повторно использует его при автоматических повторных попытках.
    const { data } = await comfy.models.run("quiver/arrow-2.5-telos-icon-set", {
      style: {
        prompt: "Rounded line icons with a 2 px stroke.",
      },
      subjects: [
        {
          text: "charging station",
        },
        {
          text: "solar panel",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"style\": {\"prompt\":\"Rounded line icons with a 2 px stroke.\"}, \"subjects\": [{\"text\":\"charging station\"},{\"text\":\"solar panel\"}]}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests`. Router возвращает `201` с `request_id`, как только запуск принят, а результат можно получить, когда он будет готов, из этого процесса или из другого. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результатов.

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
                "quiver/arrow-2.5-telos-icon-set",
                {
                    "style": {
                        "prompt": "Rounded line icons with a 2 px stroke.",
                    },
                    "subjects": [
                        {
                            "text": "charging station",
                        },
                        {
                            "text": "solar panel",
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
    const handle = await comfy.models.submit("quiver/arrow-2.5-telos-icon-set", {
      style: {
        prompt: "Rounded line icons with a 2 px stroke.",
      },
      subjects: [
        {
          text: "charging station",
        },
        {
          text: "solar panel",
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
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"style\": {\"prompt\":\"Rounded line icons with a 2 px stroke.\"}, \"subjects\": [{\"text\":\"charging station\"},{\"text\":\"solar panel\"}]}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

allow_styles

boolean

Установите значение true, чтобы этот запрос мог сохранить новый переиспользуемый стиль. В ответе тогда возвращается его sRef.

attributes

object

Необязательные атрибуты корневого элемента SVG для результата.

attributes.viewBox

object

viewBox корневого SVG результата.

attributes.viewBox.height

number

Высота viewBox.

attributes.viewBox.minX

number

Минимальная координата x для viewBox.

attributes.viewBox.minY

number

Минимальная координата y для viewBox.

attributes.viewBox.width

number

Ширина viewBox.

auto_crop

boolean

Обрезать каждую иконку по основному объекту

model

string

Идентификатор модели для генерации иконки

reasoning_effort

string

Усилие рассуждения для генерации (low, medium, high или xhigh). Если параметр не указан, Quiver использует значение по умолчанию.

sRef

string

Сохранённая ссылка на стиль из ранее полученного ответа с иконкой. Отправьте это или стиль.

settings

object

Необязательные настройки генерации. Не отправляйте temperature, top_p или presence_penalty вместе с `arrow-2.5-telos`: он не принимает параметры выборки.

settings.aspect_ratio

string

Соотношение сторон значков

settings.instructions

string

Дополнительные указания по значкам

settings.max_output_tokens

integer

Максимальное количество выходных токенов

settings.presence_penalty

number

Штраф за токены, уже присутствующие в предыдущем выводе

settings.seed

integer

Случайное зерно

settings.temperature

number

Температура выборки

settings.top_p

number

Вероятность ядерной выборки

style

object

Стиль набора иконок. Отправьте это или sRef.

style.attributes

object

Необязательные точные значения стиля

style.attributes.colors

string[]

Цвета, которые используют значки

style.attributes.line_cap

string

Окончание линии обводки (butt, Круг или square)

style.attributes.outline_solid

string

Контурные или сплошные значки (outline или solid)

style.attributes.stroke_width

number

Ширина обводки

style.attributes.viewbox_size

integer

Размер квадратной иконки viewBox

style.prompt

string

Текстовое описание стиля иконки

style.references

object[]

Необязательные референсные изображения для стиля

style.references[].base64

string

Изображение в кодировке Base64

style.references[].url

string (uri)

URL изображения из сети. Допускаются только URL http/https.Формат: `uri`

subjects

object[]

обязательно

Иконки для генерации, по одному SVG для каждого объекта

subjects[].image

object

Вход изображения для Quiver AI (URL или base64)

subjects[].image.base64

string

Изображение в кодировке Base64

subjects[].image.url

string (uri)

URL изображения из сети. Допускаются только URL http/https.Формат: `uri`

subjects[].text

string

обязательно

Тема иконки. У каждой темы в наборе должен быть уникальный текст.

Сгенерировано из схемы, которую Router предоставляет по `GET /v2/models/quiver/arrow-2.5-telos-icon-set/openapi.json`; это тот же документ, по которому он проверяет вызов до того, как запрос достигнет провайдера.

### Выходы

created

integer

обязательно

Временная метка Unix, указывающая время создания

credits

integer

Стоимость в кредитах для моделей с фиксированной стоимостью в кредитах. Не указывается для моделей с тарификацией по токенам, которые сообщают общий объём токенов в разделе «Использование».Диапазон: `0`–`…`

data

object[]

обязательно

Для каждого субъекта предусмотрен один документ. Субъект, работа с которым завершилась ошибкой, имеет статус «Ошибка».

data[].artwork_id

string

Идентификатор сгенерированной иконки

data[].mime_type

string

MIME-тип выходных данных

data[].status

string

Завершено или Ошибка

data[].subject

string

обязательно

Текст описания иконки

data[].svg

string

обязательно

Необработанная разметка SVG

id

string

обязательно

Уникальный идентификатор генерации

reasoning_effort

string

Применён уровень рассуждений Quiver

sRef

string

Ссылка на стиль набора. Отправьте её позже, в следующем запросе, чтобы повторно использовать стиль.

service_tier

string

Применено: уровень обслуживания Quiver.

style_created

boolean

Истина, если этот запрос сохранил новый стиль

usage

object

Итоговое количество токенов для запроса. `input_tokens_details` содержит кэшированные входные токены и токены записи в кэш, для которых действуют собственные тарифы.

usage.input_tokens

integer

Количество входных токеновДиапазон: `0`–`…`

usage.input_tokens_details

object

usage.input_tokens_details.cache_write_tokens

integer

Входные токены, записанные в кэшДиапазон: `0`–`…`

usage.input_tokens_details.cached_tokens

integer

Входные токены, прочитанные из кэшаДиапазон: `0`–`…`

usage.output_tokens

integer

Количество выходных токенов (токены рассуждений включены)Диапазон: `0`–`…`

usage.output_tokens_details

object

usage.output_tokens_details.reasoning_tokens

integer

Токены рассуждений, уже учтённые в output_tokensДиапазон: `0`–`…`

usage.total_tokens

integer

Всего токеновДиапазон: `0`–`…`

## Примеры

### Входы
    
    
    {
      "style": {
        "prompt": "Rounded line icons with a 2 px stroke."
      },
      "subjects": [
        {
          "text": "charging station"
        },
        {
          "text": "solar panel"
        }
      ]
    }
    

### Выходы
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "artwork_id": "art_01",
          "mime_type": "image/svg+xml",
          "status": "completed",
          "subject": "charging station",
          "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\"><path d=\"M7 2h10v20H7z\"/></svg>"
        }
      ],
      "id": "icon_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "sRef": null,
      "style_created": false,
      "usage": {
        "input_tokens": 1200,
        "input_tokens_details": {
          "cache_write_tokens": 0,
          "cached_tokens": 0
        },
        "output_tokens": 2000,
        "total_tokens": 3200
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code)

[Arrow 2.5 Telos Icon Edit](https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code)[Arrow 2.5 Telos Image To SVG](https://docs.comfy.org/ru/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code)
