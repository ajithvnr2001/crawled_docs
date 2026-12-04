---
url: https://docs.comfy.org/ru/built-in-nodes/LumaRay32ImageToVideoNode/
title: Luma Ray 3.2 \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.793930+00:00
---

# Luma Ray 3.2 Изображение в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LumaRay32ImageToVideoNode/

Luma

# Luma Ray 3.2 Изображение в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Сгенерировать видео из начального и/или конечного кадра с использованием модели Luma Ray 3.2.

Копировать страницуКопировать страницу

Сгенерировать видео из начального и/или конечного кадра с использованием модели Luma Ray 3.2. Генерации с привязкой к изображению всегда имеют длительность 5 секунд.

## Входные данные

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовый запрос для генерации видео.| STRING| Да| от 1 до 6000 символов  
`resolution`| Выходное разрешение генерируемого видео (по умолчанию: “720p”).| COMBO| Да| ”360p"  
"540p"  
"720p"  
"1080p”  
`loop`| Сделать видео бесшовно зацикленным. Недоступно, если задан `end_frame`.| BOOLEAN| Да| True  
False  
`seed`| Значение зерна для воспроизводимой генерации.| INT| Да| от 0 до 2147483647  
`start_frame`| Первый кадр генерируемого видео.| IMAGE| Нет| -  
`end_frame`| Последний кадр генерируемого видео.| IMAGE| Нет| -  
  
**Примечание:** Необходимо указать как минимум один из параметров `start_frame` или `end_frame`. Если указаны оба, сгенерированное видео будет плавно переходить от начального кадра к конечному. Опция `loop` не может быть включена, если задан `end_frame`.

## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Сгенерированное видео на выходе.| VIDEO  
`generation_id`| Уникальный идентификатор запроса на генерацию.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaRay32ImageToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `ff479c196f10153ffa09af6acfb4e286d1934aa28a5e9b413613097a2cfb5f2a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LumaRay32ImageToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LumaRay32ImageToVideoNode)

[Luma Ray 3.2 Продлить видео](https://docs.comfy.org/ru/built-in-nodes/LumaRay32ExtendVideoNode)[Luma Ray 3.2 Ключевой кадр](https://docs.comfy.org/ru/built-in-nodes/LumaRay32KeyframeNode)
