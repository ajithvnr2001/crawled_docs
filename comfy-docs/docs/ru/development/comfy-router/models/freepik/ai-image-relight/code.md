---
url: https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-image-relight/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c AI Image Relight \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:38.489303+00:00
---

# Использовать AI Image Relight с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-image-relight/code/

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



Freepik

# Использовать AI Image Relight с Comfy Router

Копировать страницуКопировать страницу

Вызов freepik/ai-image-relight через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `freepik/ai-image-relight`, предоставляемого Comfy Router от Freepik. **Вход:** текст, изображение · **Выход:** изображение

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты для Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL выполняет тот же вызов по «сырому» HTTP. **ID модели:** `freepik/ai-image-relight` **Эндпоинт:** `POST https://api.comfy.org/v2/models/freepik/ai-image-relight`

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
            "freepik/ai-image-relight",
            {
                "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                "prompt": "warm golden-hour sunlight from the left",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("freepik/ai-image-relight", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      prompt: "warm golden-hour sunlight from the left",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/freepik/ai-image-relight \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"prompt\": \"warm golden-hour sunlight from the left\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/freepik/ai-image-relight/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого процесса или из другого. Страница [Доставка из очереди](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменной окружения.
    # Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "freepik/ai-image-relight",
                {
                    "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                    "prompt": "warm golden-hour sunlight from the left",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный ответ провайдера, то же значение, что возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт свой Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("freepik/ai-image-relight", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      prompt: "warm golden-hour sunlight from the left",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, что возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/freepik/ai-image-relight/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"prompt\": \"warm golden-hour sunlight from the left\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/freepik/ai-image-relight/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/freepik/ai-image-relight/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

advanced_settings

object

advanced_settings.blacks

integer

по умолчанию:"50"

Регулирует уровень чёрного цвета на изображении.Диапазон: от `0` до `100`

advanced_settings.brightness

integer

по умолчанию:"50"

Регулирует уровень яркости на изображении.Диапазон: от `0` до `100`

advanced_settings.contrast

integer

по умолчанию:"50"

Регулирует уровень контраста на изображении.Диапазон: от `0` до `100`

advanced_settings.engine

string

по умолчанию:"\"automatic\""

Предустановка движка для изменения освещения:

  * balanced: универсальный вариант общего назначения
  * cool: ярче с более холодными тонами
  * real: направлен на улучшение фотографического качества (экспериментальное)
  * illusio: оптимизирован для иллюстраций и рисунков
  * fairy: подходит для изображений в фэнтези-тематике
  * colorful_anime: идеален для аниме, мультфильмов и ярких цветов
  * hard_transform: существенно изменяет оригинальное изображение
  * softy: слегка более мягкий эффект, подходит для графического дизайна Возможные значения: `automatic`, `balanced`, `cool`, `real`, `illusio`, `fairy`, `colorful_anime`, `hard_transform`, `softy`



advanced_settings.fixed_generation

boolean

по умолчанию:"false"

При включении одинаковые настройки будут стабильно создавать одно и то же изображение.

advanced_settings.saturation

integer

по умолчанию:"50"

Регулирует уровень насыщенности на изображении.Диапазон: от `0` до `100`

advanced_settings.transfer_light_a

string

по умолчанию:"\"automatic\""

Регулирует интенсивность переноса света.Возможные значения: `automatic`, `low`, `medium`, `normal`, `high`, `high_on_faces`

advanced_settings.transfer_light_b

string

по умолчанию:"\"automatic\""

Также изменяет интенсивность переноса света. Можно комбинировать с transfer_light_a для разных эффектов.Возможные значения: `automatic`, `composition`, `straight`, `smooth_in`, `smooth_out`, `smooth_both`, `reverse_both`, `soft_in`, `soft_out`, `soft_mid`, `strong_mid`, `style_shift`, `strong_shift`

advanced_settings.whites

integer

по умолчанию:"50"

Регулирует уровень белого цвета на изображении.Диапазон: от `0` до `100`

change_background

boolean

по умолчанию:"true"

При включении меняет фон на основе промпта и/или референсного изображения. Полезно для размещения товаров и портретов.

image

string

обязательно

Base64 или URL изображения для изменения освещения

interpolate_from_original

boolean

по умолчанию:"false"

При включении итоговое изображение интерполируется от оригинала с помощью ползунка силы переноса света.

light_transfer_strength

integer

по умолчанию:"100"

Уровень интенсивности переноса света. 0% сохраняет максимальную близость к оригиналу, 100% означает максимальный перенос.Диапазон: от `0` до `100`

preserve_details

boolean

по умолчанию:"true"

Сохраняет текстуру и мелкие детали оригинального изображения. Подходит для предметной съёмки, текстов и т. п.

prompt

string

Вы можете направлять процесс генерации и влиять на перенос света с помощью описательного промпта. ВАЖНО: вы можете подчеркнуть определённые аспекты света в промпте, указав число в скобках от 1 до 1.4, например «(dark scene:1.3)».

style

string

по умолчанию:"\"standard\""

Пресет стиля для операции изменения освещения.Возможные значения: `standard`, `darker_but_realistic`, `clean`, `smooth`, `brighter`, `contrasted_n_hdr`, `just_composition`

transfer_light_from_lightmap

string

Base64 или URL карты освещения для переноса света. Несовместимо с «transfer_light_from_reference_image».

transfer_light_from_reference_image

string

Base64 или URL референсного изображения для переноса света. Несовместимо с «transfer_light_from_lightmap».

webhook_url

string (uri)

Необязательный URL обратного вызова, который будет получать асинхронные уведомления при каждом изменении статуса задачи.Формат: `uri`

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/freepik/ai-image-relight/openapi.json`, это тот же документ, по которому проверяется вызов до того, как запрос достигнет провайдера.

### Выходы

data

object

обязательно

data.generated

string (uri)[]

обязательно

URL-адреса изображений завершённой генерации. Присутствуют и не пусты в документе, который возвращает Router; этот список и есть результат. Ссылки принадлежат Freepik и истекают.

data.status

string

обязательно

Возможные значения: `COMPLETED`

data.task_id

string (uuid)

Формат: `uuid`

## Примеры

### Входы
    
    
    {
      "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      "prompt": "warm golden-hour sunlight from the left"
    }
    

### Выходы
    
    
    {
      "data": {
        "generated": [
          "https://example.invalid/freepik/ai-image-relight/relit.png"
        ],
        "status": "COMPLETED",
        "task_id": "046b6c7f-0b8a-43b9-b35d-6489e6daee91"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/freepik/ai-image-relight/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/freepik/ai-image-relight/code)

[Patina](https://docs.comfy.org/ru/development/comfy-router/models/fal/patina/code)[AI Image Style Transfer](https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-image-style-transfer/code)
