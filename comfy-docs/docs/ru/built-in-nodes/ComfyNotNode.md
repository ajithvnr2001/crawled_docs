---
url: https://docs.comfy.org/ru/built-in-nodes/ComfyNotNode/
title: \u041d\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:13.862999+00:00
---

# Не - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfyNotNode/

Logic

# Не - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Not выполняет логическую операцию NOT над любым входным значением.

Копировать страницуКопировать страницу

Узел Not выполняет логическую операцию NOT над любым входным значением. Он возвращает True, когда входное значение считается ложным (например, 0, пустая строка, None или False), и возвращает False, когда входное значение истинно, следуя стандартным правилам Python для определения истинности.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`значение`| Входное значение, которое нужно инвертировать. Принимается любой тип данных, и значение оценивается по правилам истинности Python.| ANY| Да| Любое значение  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Логическая инверсия входного значения. Возвращает True, если входное значение ложно, и False, если входное значение истинно.| BOOLEAN  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyNotNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `24bbe667a0800b187d991b24894794e2ce710256200a2667ff391c1e644963a5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfyNotNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfyNotNode)

[И](https://docs.comfy.org/ru/built-in-nodes/ComfyAndNode)[ИЛИ](https://docs.comfy.org/ru/built-in-nodes/ComfyOrNode)
