---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftCreateStyleNode/
title: Recraft \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u0441\u0442\u0438\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.432579+00:00
---

# Recraft Создать стиль - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftCreateStyleNode/

Recraft

# Recraft Создать стиль - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создает пользовательский стиль для генерации изображений путем загрузки референсных изображений.

Копировать страницуКопировать страницу

Этот узел создает пользовательский стиль для генерации изображений путем загрузки референсных изображений. Вы можете загрузить от 1 до 5 изображений для определения нового стиля, и узел вернет уникальный идентификатор стиля, который можно использовать с другими узлами Recraft. Общий суммарный размер файлов всех загруженных изображений не должен превышать 5 МБ.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`стиль`| Базовый стиль генерируемых изображений.| STRING| Да| `"realistic_image"`  
`"digital_illustration"`  
`изображения`| Набор из 1–5 референсных изображений, используемых для создания пользовательского стиля.| IMAGE| Да| от 1 до 5 изображений  
  
**Примечание:** Общий размер файлов всех изображений во входном параметре `images` должен быть менее 5 МБ. При превышении этого лимита узел выдаст ошибку.

## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`style_id`| Уникальный идентификатор для вновь созданного пользовательского стиля.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftCreateStyleNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `36340e64d90b3edbbecedf15ac123adaabb5bc0c950183d2df6627dc873da61c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftCreateStyleNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftCreateStyleNode)

[Recraft Controls](https://docs.comfy.org/ru/built-in-nodes/RecraftControls)[Recraft Creative Upscale Image](https://docs.comfy.org/ru/built-in-nodes/RecraftCreativeUpscaleNode)
