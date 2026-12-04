---
url: https://docs.comfy.org/ru/built-in-nodes/ResizeImagesByShorterEdge/
title: \u0418\u0437\u043c\u0435\u043d\u0438\u0442\u044c \u0440\u0430\u0437\u043c\u0435\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u043f\u043e \u043a\u043e\u0440\u043e\u0442\u043a\u043e\u0439 \u0441\u0442\u043e\u0440\u043e\u043d\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:56.312795+00:00
---

# Изменить размер изображений по короткой стороне - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ResizeImagesByShorterEdge/

Transform

# Изменить размер изображений по короткой стороне - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел изменяет размер изображений таким образом, чтобы более короткая сторона соответствовала заданной длине, сохраняя исходное соотношение сторон.

Копировать страницуКопировать страницу

Этот узел изменяет размер изображений таким образом, чтобы более короткая сторона соответствовала заданной длине, сохраняя исходное соотношение сторон. Он вычисляет новые размеры на основе целевой длины для более короткой стороны и возвращает изменённое изображение.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Входное изображение для изменения размера.| IMAGE| Да| -  
`shorter_edge`| Целевая длина для более короткой стороны. (по умолчанию: 512)| INT| Да| от 1 до 8192  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Изменённое изображение, у которого более короткая сторона соответствует заданной целевой длине.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeImagesByShorterEdge/ru.md)

* * *

**Source fingerprint (SHA-256):** `011949390faa9032587aec210d9e38d55b79e474c7a6dcd5d3c0e75594a1fc29`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ResizeImagesByShorterEdge.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ResizeImagesByShorterEdge)

[Изменить размер изображений по длинной стороне](https://docs.comfy.org/ru/built-in-nodes/ResizeImagesByLongerEdge)[Дополнить изображение](https://docs.comfy.org/ru/built-in-nodes/PadImageNode)
