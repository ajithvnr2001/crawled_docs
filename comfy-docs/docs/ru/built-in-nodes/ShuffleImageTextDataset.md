---
url: https://docs.comfy.org/ru/built-in-nodes/ShuffleImageTextDataset/
title: \u041f\u0435\u0440\u0435\u043c\u0435\u0448\u0430\u0442\u044c \u043d\u0430\u0431\u043e\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u0438 \u0442\u0435\u043a\u0441\u0442\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.963223+00:00
---

# Перемешать набор изображений и текстов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ShuffleImageTextDataset/

Batch

# Перемешать набор изображений и текстов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел перемешивает список изображений и список текстов вместе, сохраняя их парные связи.

Копировать страницуКопировать страницу

Этот узел перемешивает список изображений и список текстов вместе, сохраняя их парные связи. Для определения порядка перемешивания используется случайное начальное число (seed), что гарантирует одинаковое перемешивание одних и тех же входных списков при повторном использовании того же seed.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`images`| Список изображений для перемешивания.| IMAGE| Да| -  
`texts`| Список текстов для перемешивания.| STRING| Да| -  
`seed`| Случайное начальное число. Порядок перемешивания определяется этим значением (по умолчанию: 0).| INT| Нет| от 0 до 18446744073709551615  
  
**Примечание:** Входные данные `images` и `texts` должны быть списками одинаковой длины. Узел сопоставит первое изображение с первым текстом, второе изображение со вторым текстом и так далее, после чего перемешает эти пары вместе.

## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`images`| Перемешанный список изображений.| IMAGE  
`texts`| Перемешанный список текстов с сохранением исходных парных связей с изображениями.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ShuffleImageTextDataset/ru.md)

* * *

**Source fingerprint (SHA-256):** `c87cef780c98b1cf2a58a7d5faf4399c85edd647a9fdba693d008152e43d9c99`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ShuffleImageTextDataset.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ShuffleImageTextDataset)

[Перемешать набор изображений](https://docs.comfy.org/ru/built-in-nodes/ShuffleDataset)[Разделить изображение на список тайлов](https://docs.comfy.org/ru/built-in-nodes/SplitImageToTileList)
