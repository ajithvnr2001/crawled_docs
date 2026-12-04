---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPMergeAdd/
title: \u0421\u043b\u043e\u0436\u0435\u043d\u0438\u0435 CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.105471+00:00
---

# Сложение CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPMergeAdd/

Merging

# Сложение CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CLIPMergeAdd объединяет две CLIP-модели, добавляя патчи из второй модели в первую.

Копировать страницуКопировать страницу

Узел CLIPMergeAdd объединяет две CLIP-модели, добавляя патчи из второй модели в первую. Он создаёт копию первой CLIP-модели и выборочно включает ключевые патчи из второй модели, исключая идентификаторы позиций и параметры logit scale. Это позволяет объединять компоненты CLIP-модели, сохраняя структуру базовой модели.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip1`| Базовая CLIP-модель, которая будет клонирована и использована как основа для объединения| CLIP| Да| -  
`clip2`| Дополнительная CLIP-модель, предоставляющая ключевые патчи, которые будут добавлены в базовую модель| CLIP| Да| -  
  
Ключи, оканчивающиеся на `.position_ids` или `.logit_scale`, из `clip2` пропускаются, поэтому эти параметры сохраняют значения из `clip1`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CLIP`| Объединённая CLIP-модель, содержащая структуру базовой модели с добавленными патчами из дополнительной модели| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPMergeAdd/ru.md)

* * *

**Source fingerprint (SHA-256):** `e6271ea9139598eb580f79ce63ff5d92307d7ed93f57cdc666c5e022b671a0dd`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPMergeAdd.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPMergeAdd)

[Сохранить сheckpoint](https://docs.comfy.org/ru/built-in-nodes/CheckpointSave)[Простое слияние CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPMergeSimple)
