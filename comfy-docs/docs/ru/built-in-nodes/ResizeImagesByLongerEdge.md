---
url: https://docs.comfy.org/ru/built-in-nodes/ResizeImagesByLongerEdge/
title: \u0418\u0437\u043c\u0435\u043d\u0438\u0442\u044c \u0440\u0430\u0437\u043c\u0435\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u043f\u043e \u0434\u043b\u0438\u043d\u043d\u043e\u0439 \u0441\u0442\u043e\u0440\u043e\u043d\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:56.256073+00:00
---

# Изменить размер изображений по длинной стороне - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ResizeImagesByLongerEdge/

Transform

# Изменить размер изображений по длинной стороне - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел “Resize Images by Longer Edge” (Изменение размера изображений по длинной стороне) изменяет размер одного или нескольких изображений так

Копировать страницуКопировать страницу

Узел “Resize Images by Longer Edge” (Изменение размера изображений по длинной стороне) изменяет размер одного или нескольких изображений так, чтобы их самая длинная сторона соответствовала заданной целевой длине. Он автоматически определяет, какая сторона (ширина или высота) длиннее, и масштабирует другую сторону пропорционально, сохраняя исходное соотношение сторон. Это полезно для стандартизации размеров изображений на основе их наибольшего измерения.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Входное изображение или пакет изображений для изменения размера.| IMAGE| Да| -  
`longer_edge`| Целевая длина для длинной стороны. Короткая сторона будет масштабирована пропорционально. (по умолчанию: 1024)| INT| Да| 1 - 8192  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`images`| Измененное изображение или пакет изображений. На выходе будет то же количество изображений, что и на входе, при этом длинная сторона каждого из них будет соответствовать указанной длине `longer_edge`.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeImagesByLongerEdge/ru.md)

* * *

**Source fingerprint (SHA-256):** `687d5f159967eccbf64f0ec529ae6edeb94f4707ae10a3c75a5d0b08c86dd828`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ResizeImagesByLongerEdge.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ResizeImagesByLongerEdge)

[Изменение размера и заполнение изображения](https://docs.comfy.org/ru/built-in-nodes/ResizeAndPadImage)[Изменить размер изображений по короткой стороне](https://docs.comfy.org/ru/built-in-nodes/ResizeImagesByShorterEdge)
