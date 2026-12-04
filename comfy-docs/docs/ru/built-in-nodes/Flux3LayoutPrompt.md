---
url: https://docs.comfy.org/ru/built-in-nodes/Flux3LayoutPrompt/
title: \u041f\u0440\u043e\u043c\u043f\u0442 \u043c\u0430\u043a\u0435\u0442\u0430 FLUX 3 Image - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:21.524231+00:00
---

# Промпт макета FLUX 3 Image - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Flux3LayoutPrompt/

FLUX

# Промпт макета FLUX 3 Image - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт таблицу компоновки, которую FLUX 3 Image считывает из промпта.

Копировать страницуКопировать страницу

Создаёт таблицу компоновки, которую FLUX 3 Image считывает из промпта. Он берёт элементы, нарисованные в узле Create Bounding Boxes, и добавляет их к вашему промпту в виде списка боксов, каждый из которых имеет id, координаты и описание. Ссылайтесь на бокс в промпте как `<obj_N>`, чтобы привязать слова к этой области, затем подключите выход к входу `prompt` узла FLUX 3 Image. Если элементы не подключены, промпт возвращается без изменений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текст промпта. Ссылайтесь на бокс N как `<obj_N>`, чтобы привязать к нему слова.| STRING| Да| -  
`element`| Элементы для размещения в компоновке, взятые из узла Create Bounding Boxes. Цветовые палитры не используются, поэтому указывайте цвета в описании.| ARRAY| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`prompt`| Промпт с добавленной таблицей компоновки боксов, готовый для подачи в узел FLUX 3 Image.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Flux3LayoutPrompt/ru.md)

* * *

**Source fingerprint (SHA-256):** `ac8f61701c8da0a6fc8361aeebf7fc5e7aa338ce6ad8689718904caa9c53e3b8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Flux3LayoutPrompt.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Flux3LayoutPrompt)

[Кодирование текста CLIP Flux](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeFlux)[FluxDisableGuidance](https://docs.comfy.org/ru/built-in-nodes/FluxDisableGuidance)
