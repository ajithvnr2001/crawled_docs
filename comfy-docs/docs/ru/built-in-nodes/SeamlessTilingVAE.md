---
url: https://docs.comfy.org/ru/built-in-nodes/SeamlessTilingVAE/
title: \u0411\u0435\u0441\u0448\u043e\u0432\u043d\u043e\u0435 \u0437\u0430\u043c\u043e\u0449\u0435\u043d\u0438\u0435 (VAE) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:31.620335+00:00
---

# Бесшовное замощение (VAE) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SeamlessTilingVAE/

Patch

# Бесшовное замощение (VAE) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Обеспечивает кодирование и декодирование VAE с заворачиванием краёв изображения, чтобы при тайлинге изображений не было швов.

Копировать страницуКопировать страницу

Обеспечивает кодирование и декодирование VAE с заворачиванием краёв изображения, чтобы при тайлинге изображений не было швов. Используйте вместе с Seamless Tiling, который патчит модель таким же образом.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`vae`| VAE для патчинга.| VAE| Да| -  
`tile_x`| Заворачивать левый и правый края (по умолчанию: True).| BOOLEAN| Да| True или False  
`tile_y`| Заворачивать верхний и нижний края (по умолчанию: True).| BOOLEAN| Да| True или False  
  
**Примечание:** Установите оба параметра в false, если изображение не должно тайлиться, чтобы его противоположные края не смешивались друг с другом.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`vae`| Пропатченный VAE с включённым заворачиванием краёв.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeamlessTilingVAE/ru.md)

* * *

**Source fingerprint (SHA-256):** `bfbdf592d3f211b00dbbbef603765e74b158d8a6d4ddfea2137aeb86747fdf8c`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SeamlessTilingVAE.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SeamlessTilingVAE)

[Бесшовное замощение](https://docs.comfy.org/ru/built-in-nodes/SeamlessTiling)[Адаптивное проекционное управление](https://docs.comfy.org/ru/built-in-nodes/APG)
