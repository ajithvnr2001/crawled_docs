---
url: https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-gen-fill/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c Image Edit Gen Fill \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:32.814618+00:00
---

# Использовать Image Edit Gen Fill с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-gen-fill/code/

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



Bria

# Использовать Image Edit Gen Fill с Comfy Router

Копировать страницуКопировать страницу

Вызов bria/image-edit-gen-fill через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `bria/image-edit-gen-fill`, предоставляемого Comfy Router от Bria. **Вход:** изображение, текст · **Выход:** изображение

## Быстрый старт

Создайте ключ в [своём рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Фрагменты на Python и TypeScript используют Comfy SDK (`pip install comfy-sdk` и `npm install @comfyorg/sdk`); фрагмент cURL делает тот же вызов по чистому HTTP. **ID модели:** `bria/image-edit-gen-fill` **Эндпоинт:** `POST https://api.comfy.org/v2/models/bria/image-edit-gen-fill`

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
            "bria/image-edit-gen-fill",
            {
                "image": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
                "mask": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
                "prompt": "a small green leaf",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // SDK автоматически создаёт ключ идемпотентности и переиспользует его при автоматических повторах.
    const { data } = await comfy.models.run("bria/image-edit-gen-fill", {
      image: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
      mask: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
      prompt: "a small green leaf",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image-edit-gen-fill \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==\", \"mask\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=\", \"prompt\": \"a small green leaf\"}"
    

То же тело запроса, отправленное на `POST https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests`. Router отвечает `201` с `request_id`, как только запуск принят, а результат забирается, когда он готов, из этого или другого процесса. [Доставка через очередь](https://docs.comfy.org/ru/development/comfy-router/queue) описывает статус, отмену и получение результата.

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
                "bria/image-edit-gen-fill",
                {
                    "image": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
                    "mask": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
                    "prompt": "a small green leaf",
                },
            )
            print("request_id:", handle.request_id)  # вместе с ID модели это всё, что нужно другому процессу
    
            # Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Собственный payload провайдера, то же значение, которое возвращает models.run().
            # Запрос, который завершился ошибкой или был отменён, вызывает здесь типизированную ошибку Router.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Читает COMFY_API_KEY из переменной окружения.
    // Каждый вызов submit() создаёт собственный Idempotency-Key и переиспользует его при автоматических повторах.
    const handle = await comfy.models.submit("bria/image-edit-gen-fill", {
      image: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
      mask: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
      prompt: "a small green leaf",
    });
    console.log("requestId:", handle.requestId); // вместе с ID модели это всё, что нужно другому процессу
    
    // Опрашивайте, пока запрос не завершится, выдерживая Retry-After, который указывает сервер.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Тот же результат, который возвращает models.run(). Запрос, который завершился ошибкой или был отменён, отклоняется здесь.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Отправка. Router отвечает 201 с request_id, status_url, response_url и cancel_url.
    curl https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==\", \"mask\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=\", \"prompt\": \"a small green leaf\"}"
    
    # 2. Опрашивайте, пока статус не станет COMPLETED, выдерживая Retry-After секунд, указанные в каждом ответе.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Получение результата. 200 с нативным выводом модели, 202 с телом статуса, пока запрос ещё выполняется.
    curl https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Схема

### Входы

image

string

обязательно

Изображение для редактирования. Поддерживаемые типы входных данных: строка в кодировке Base64 или URL, указывающий на общедоступный файл изображения. Допустимые форматы: JPEG, JPG, PNG, WEBP.

mask

string

обязательно

Маска, определяющая область заливки. Строка в кодировке Base64 или URL, указывающий на общедоступный файл изображения. Белые пиксели (255) отмечают область, в которую выполняется генерация, черные пиксели (0) сохраняются.

negative_prompt

string

Текстовый промпт, задающий концепции, стили или объекты, которые нужно исключить из сгенерированной области.

preserve_alpha

boolean

Управляет тем, сохраняются ли частично прозрачные области входного изображения в выходном.

prompt

string

обязательно

Текстовое описание того, что нужно сгенерировать внутри области, заданной маской.

prompt_content_moderation

boolean

Если включено, к промпту применяется модерация содержимого. Возвращает 422, если промпт не проходит модерацию.

refine_prompt

boolean

Если указано true (значение по умолчанию), промпт автоматически корректируется для оптимальных результатов генерации.

seed

integer

Seed для детерминированной генерации. Если не задан, используется случайный seed.

sync

boolean

Должен быть false или не указан. Синхронный режим Bria (true) отклоняется, а не пересылается, как в Comfy Router, так и в собственном маршруте `/proxy/` этой операции: Comfy Router фиксирует режим возврата перед отправкой и опрашивает результат внутри вызова, а маршрут `/proxy/` возвращает request_id и status_url для опроса.

visual_input_content_moderation

boolean

Если включено, к входному визуальному содержимому применяется модерация содержимого. Возвращает 422, если изображение не проходит модерацию.

visual_output_content_moderation

boolean

Если включено, к выходному визуальному содержимому применяется модерация содержимого. Возвращает 422, если выходные данные не проходят модерацию.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/bria/image-edit-gen-fill/openapi.json`, того же документа, по которому он проверяет вызов до того, как запрос достигает провайдера.

### Выходы

error

object

Объект ошибки (присутствует только при статусе ERROR)

error.code

integer

Код ошибки.

error.details

string

Дополнительные детали ошибки.

error.message

string

Сообщение об ошибке.

request_id

string

Уникальный идентификатор запроса.

result

object

Объект результата (присутствует только при статусе COMPLETED)

result.image_url

string

URL сгенерированного или отредактированного изображения.

result.prompt

string

Исходный промпт.

result.refined_prompt

string

Уточненная версия промпта или null при генерации со статусом COMPLETED, которую Bria не уточняла. Может быть null, потому что ключ ПРИСУТСТВУЕТ и содержит null, а не опущен; наблюдалось в реальной работе на bria/image-edit-gen-fill.

result.seed

integer

Seed, использованный для генерации.

result.structured_instruction

string

Структурированная инструкция: JSON-документ, сериализованный в виде строки, возвращаемый `/v2/structured_instruction/generate`. Эта операция не заполняет ни один из URL.

result.structured_prompt

string

Подробный структурированный промпт в формате JSON.

result.video_url

string

URL сгенерированного видео.

status

string

Текущий статус запроса.Возможные значения: `IN_PROGRESS`, `COMPLETED`, `ERROR`, `UNKNOWN`

## Примеры

### Вход
    
    
    {
      "image": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
      "mask": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
      "prompt": "a small green leaf"
    }
    

### Выход
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image-edit-remove-background/generated.png",
        "seed": 42
      },
      "status": "COMPLETED"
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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/bria/image-edit-gen-fill/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/bria/image-edit-gen-fill/code)

[Image Edit Expand](https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-expand/code)[Image Edit Increase Resolution](https://docs.comfy.org/ru/development/comfy-router/models/bria/image-edit-increase-resolution/code)
