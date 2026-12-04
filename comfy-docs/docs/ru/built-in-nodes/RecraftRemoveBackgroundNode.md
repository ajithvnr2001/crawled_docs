---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftRemoveBackgroundNode/
title: Recraft Remove Background - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.277984+00:00
---

# Recraft Remove Background - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftRemoveBackgroundNode/

Recraft

# Recraft Remove Background - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел удаляет фон с изображений с помощью сервиса Recraft API.

Копировать страницуКопировать страницу

Этот узел удаляет фон с изображений с помощью сервиса Recraft API. Он обрабатывает каждое изображение во входном пакете по отдельности и возвращает как обработанные изображения с прозрачным фоном, так и соответствующие альфа-маски, указывающие области удалённого фона.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение(я) для обработки с целью удаления фона. Каждое изображение в пакете обрабатывается по отдельности.| IMAGE| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Обработанные изображения с прозрачным фоном (формат RGBA)| IMAGE  
`mask`| Маски альфа-канала, указывающие области удалённого фона, в формате B,H,W| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftRemoveBackgroundNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `702dfdf2751d5ca33f23e10c0968496887514a21da7a0c42e3636a0ed4e82311`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftRemoveBackgroundNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftRemoveBackgroundNode)

[Recraft: Изображение в изображение](https://docs.comfy.org/ru/built-in-nodes/RecraftImageToImageNode)[Recraft Замена Фона](https://docs.comfy.org/ru/built-in-nodes/RecraftReplaceBackgroundNode)
