---
url: https://docs.comfy.org/ru/built-in-nodes/ShuffleDataset/
title: \u041f\u0435\u0440\u0435\u043c\u0435\u0448\u0430\u0442\u044c \u043d\u0430\u0431\u043e\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.644802+00:00
---

# Перемешать набор изображений - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ShuffleDataset/

Batch

# Перемешать набор изображений - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Shuffle Dataset принимает список изображений и случайным образом изменяет их порядок.

Копировать страницуКопировать страницу

Узел Shuffle Dataset принимает список изображений и случайным образом изменяет их порядок. Для управления случайностью используется значение seed, что позволяет воспроизвести тот же порядок перемешивания. Это полезно для рандомизации последовательности изображений в наборе данных перед обработкой.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`images`| Список изображений для перемешивания.| IMAGE| Да| -  
`seed`| Случайное зерно. Значение 0 будет каждый раз создавать новый порядок перемешивания. (по умолчанию: 0)| INT| Нет| от 0 до 18446744073709551615  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`images`| Тот же список изображений, но в новом, случайно перемешанном порядке.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ShuffleDataset/ru.md)

* * *

**Source fingerprint (SHA-256):** `0b8442029995bdcedf1df0cb8d27d87aa529fb1021d911ed3016a6a7e788b246`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ShuffleDataset.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ShuffleDataset)

[Повторить партию изображений](https://docs.comfy.org/ru/built-in-nodes/RepeatImageBatch)[Перемешать набор изображений и текстов](https://docs.comfy.org/ru/built-in-nodes/ShuffleImageTextDataset)
