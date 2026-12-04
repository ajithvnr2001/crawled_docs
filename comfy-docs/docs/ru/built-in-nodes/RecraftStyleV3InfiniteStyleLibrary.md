---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary/
title: Recraft Style - Infinite Style Library - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.525247+00:00
---

# Recraft Style - Infinite Style Library - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary/

Recraft

# Recraft Style - Infinite Style Library - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел позволяет выбрать стиль из бесконечной библиотеки стилей Recraft с использованием существующего UUID.

Копировать страницуКопировать страницу

Этот узел позволяет выбрать стиль из бесконечной библиотеки стилей Recraft с использованием существующего UUID. Он извлекает информацию о стиле на основе указанного идентификатора стиля и возвращает её для использования в других узлах Recraft.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`style_id`| UUID стиля из бесконечной библиотеки стилей.| STRING| Да| Любой допустимый UUID  
  
**Примечание:** Входной параметр `style_id` не может быть пустым. Если указана пустая строка, узел вызовет исключение.

## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`recraft_style`| Выбранный объект стиля из бесконечной библиотеки стилей Recraft| STYLEV3  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3InfiniteStyleLibrary/ru.md)

* * *

**Source fingerprint (SHA-256):** `37d7d9eff1232cc17912c6fca908dc5b8c404c0b6cf0a36e8fecc837ff2a1eea`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary)

[Recraft Стиль - Цифровая иллюстрация](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3DigitalIllustration)[Recraft Style - Логотип Растр](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3LogoRaster)
