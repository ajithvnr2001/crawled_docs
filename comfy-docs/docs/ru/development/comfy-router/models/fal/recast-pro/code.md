---
url: https://docs.comfy.org/ru/development/comfy-router/models/fal/recast-pro/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Recast Pro \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:36.164589+00:00
---

# Использовать Recast Pro с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/fal/recast-pro/code/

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



fal

# Использовать Recast Pro с Comfy Router

Копировать страницуКопировать страницу

Вызов fal/recast-pro через Comfy Router: эндпоинт, форма запроса и ответ Router.

Копировать страницуКопировать страницу

Справочник по API для `fal/recast-pro`, предоставляемого Comfy Router от fal. **Вход:** Видео, Изображение, Текст · **Выход:** Видео + Аудио

Эта модель работает только через очередь. Отправьте запрос на `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` и опрашивайте результат, как показано во фрагментах ниже. Синхронный маршрут (`POST /v2/models/fal/recast-pro`) отвечает `403` / `not_enabled`. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и сбор результатов.

## Быстрый старт

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. В сниппетах на Python и TypeScript используются Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); сниппет cURL выполняет тот же вызов напрямую по HTTP. **ID модели:** `fal/recast-pro` **Эндпоинт:** `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` Router отвечает `201` с `request_id`, как только запуск принят, а результат получается, когда он готов, из этого процесса или из другого.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Читает COMFY_API_KEY из переменных среды.
    # Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его при автоматических повторах.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "fal/recast-pro",
                {
                    "prompt": "Replace the person with @Image1.",
                    "reference_image_urls": ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
                    "resolution": "480p",
                    "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте до завершения запроса, ожидая Retry-After, указанный сервером.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственные данные провайдера, то же значение, которое возвращает models.run().
            # Запрос с ошибкой или отменённый здесь вызывает типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменных среды.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и повторно использует его при автоматических повторах.
    const handle = await comfy.models.submit("fal/recast-pro", {
      prompt: "Replace the person with @Image1.",
      reference_image_urls: ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
      resolution: "480p",
      video_url: "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте до завершения запроса, ожидая Retry-After, указанный сервером.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // То же значение, которое возвращает models.run(). Запрос с ошибкой или отменённый здесь отклоняется.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправьте запрос. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Replace the person with @Image1.\", \"reference_image_urls\": [\"https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg\"], \"resolution\": \"480p\", \"video_url\": \"https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, ожидая указанное в каждом ответе число секунд Retry-After.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получите результат. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

enable_safety_checker

boolean

по умолчанию:"true"

Включает или отключает проверку безопасности fal.

keep_original_outfit

boolean

по умолчанию:"false"

Вкл.: новые люди всегда носят одежду тех, кого они заменяют, а из фотографий берутся только лицо и волосы. Выкл.: решает промпт.

prompt

string

Необязательно. Кто в кого превращается и во что они одеты, например «Replace the dog with @Image1.» Промпт, в котором названа одна фотография, должен назвать их все. Без промпта на всех фотографиях показан один и тот же новый человек или животное, который заменяет главного персонажа в видео.

reference_image_urls

string[]

обязательно

URL от одной до 10 фотографий нового человека или животного или двух новых. Промпт обращается к ним как @Image1, @Image2 и так далее в этом порядке.

resolution

string

по умолчанию:"\"720p\""

Разрешение вывода: 480p, 720p или 1080p. Цена за секунду вывода удваивается на каждом шаге вверх.

video_url

string

обязательно

URL исходного видео (MP4, MOV, WebM, M4V или GIF). fal принимает видео длительностью от 5 до 45 секунд. Выход такой же длины, как источник, и fal выставляет счёт за каждую секунду вывода.

Сгенерировано из схемы, которую Router отдаёт по `GET /v2/models/fal/recast-pro/openapi.json`, того же документа, по которому он проверяет вызов, прежде чем запрос достигает провайдера.

### Выходы

video

object

обязательно

Файл видео с заменой (recast) со звуком исходного видео.

video.content_type

string

MIME-тип видеофайла.

video.file_name

string

Имя видеофайла.

video.file_size

integer

Размер видеофайла в байтах.

video.url

string

обязательно

URL видео с заменой.

## Примеры

### Входы
    
    
    {
      "prompt": "Replace the person with @Image1.",
      "reference_image_urls": [
        "https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"
      ],
      "resolution": "480p",
      "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4"
    }
    

### Выходы
    
    
    {
      "video": {
        "content_type": "video/mp4",
        "file_name": "recast.mp4",
        "file_size": 2206219,
        "url": "https://example.invalid/fal/recast-pro/recast.mp4"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/fal/recast-pro/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/fal/recast-pro/code)

[Patina](https://docs.comfy.org/ru/development/comfy-router/models/fal/patina/code)[S2.1 Pro](https://docs.comfy.org/ru/development/comfy-router/models/fishaudio/s2-1-pro/code)
