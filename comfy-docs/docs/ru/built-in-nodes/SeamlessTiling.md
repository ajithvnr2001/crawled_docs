---
url: https://docs.comfy.org/ru/built-in-nodes/SeamlessTiling/
title: \u0411\u0435\u0441\u0448\u043e\u0432\u043d\u043e\u0435 \u0437\u0430\u043c\u043e\u0449\u0435\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:31.864833+00:00
---

# Бесшовное замощение - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SeamlessTiling/

Patch

# Бесшовное замощение - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Позволяет модели генерировать бесшовно стыкующиеся изображения за счёт замыкания внимания по краям изображения.

Копировать страницуКопировать страницу

Позволяет модели генерировать бесшовно стыкующиеся изображения за счёт замыкания внимания по краям изображения. Используйте его вместе с Seamless Tiling (VAE), чтобы при декодировании также выполнялось замыкание краёв.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель для патчинга.| MODEL| Да| -  
`tile_x`| Замыкать внимание по левому и правому краям (по умолчанию: True).| BOOLEAN| Да| True или False  
`tile_y`| Замыкать внимание по верхнему и нижнему краям (по умолчанию: True).| BOOLEAN| Да| True или False  
  
**Примечание:** Поддерживаемые модели: Flux.1, Flux.3, Krea 2, Qwen Image и Qwen Image Edit, Qwen Image 2.1, Z-Image, Ideogram 4 и 4.6, MOSS-Image, MiniMax H3 (замыкание для каждого видеокадра) и MiniMax H3 Image. Если и `tile_x`, и `tile_y` отключены, патч ничего не делает.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Пропатченная модель с включённым замыканием по краям.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeamlessTiling/ru.md)

* * *

**Source fingerprint (SHA-256):** `95def701c14f4575da917f0e869bea1a679e05af08720f44d171d7bc86de336b`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SeamlessTiling.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SeamlessTiling)

[Окна контекста MiniMax H3](https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3ContextWindows)[Бесшовное замощение (VAE)](https://docs.comfy.org/ru/built-in-nodes/SeamlessTilingVAE)
