---
url: https://docs.comfy.org/ru/built-in-nodes/SeedNode/
title: Seed - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:04.730629+00:00
---

# Seed - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SeedNode/

Utilities

# Seed - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Seed предоставляет целочисленное значение, которое можно использовать в качестве seed для управления воспроизводимостью случайных операций в других узлах.

Копировать страницуКопировать страницу

Узел Seed предоставляет целочисленное значение, которое можно использовать в качестве seed для управления воспроизводимостью случайных операций в других узлах. Предоставляя согласованное начальное значение, он помогает сохранять повторяемость результатов генерации при необходимости.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`seed`| Значение seed для использования. Опция control after generate определяет, остаётся ли значение фиксированным или изменяется после каждой генерации; в этом узле она установлена на fixed.| INT| Да| 0 до 9223372036854775807  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`seed`| Сгенерированное значение seed.| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeedNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `19f9b22945bb152ff5066195067f1b6b4c006589f26c7533fad905044ac3b7fa`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SeedNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SeedNode)

[Выбор разрешения](https://docs.comfy.org/ru/built-in-nodes/ResolutionSelector)[MarkdownNote](https://docs.comfy.org/ru/built-in-nodes/MarkdownNote)
