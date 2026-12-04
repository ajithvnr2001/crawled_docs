---
url: https://docs.comfy.org/ru/built-in-nodes/LatentAdd/
title: \u0414\u043e\u0431\u0430\u0432\u0438\u0442\u044c \u043b\u0430\u0442\u0435\u043d\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:34.516353+00:00
---

# Добавить латент - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentAdd/

Advanced

# Добавить латент - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentAdd предназначен для сложения двух латентных представлений.

Копировать страницуКопировать страницу

Узел LatentAdd предназначен для сложения двух латентных представлений. Он обеспечивает объединение признаков или характеристик, закодированных в этих представлениях, путём поэлементного сложения.

## Входы

Параметр| Описание| Тип данных  
---|---|---  
`образцы1`| Первый набор латентных сэмплов для сложения. Представляет собой один из входов, признаки которого объединяются с другим набором латентных сэмплов.| `LATENT`  
`образцы2`| Второй набор латентных сэмплов для сложения. Служит другим входом, признаки которого объединяются с первым набором латентных сэмплов путём поэлементного сложения.| `LATENT`  
  
## Выходы

Параметр| Описание| Тип данных  
---|---|---  
`latent`| Результат поэлементного сложения двух латентных сэмплов, представляющий собой новый набор латентных сэмплов, объединяющий признаки обоих входов.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentAdd/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentAdd.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentAdd)

[Операция латента: тональная карта Рейнхарда](https://docs.comfy.org/ru/built-in-nodes/LatentOperationTonemapReinhard)[Поведение сида партии латентов](https://docs.comfy.org/ru/built-in-nodes/LatentBatchSeedBehavior)
