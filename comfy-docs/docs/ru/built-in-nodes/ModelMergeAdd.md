---
url: https://docs.comfy.org/ru/built-in-nodes/ModelMergeAdd/
title: \u0421\u043b\u0438\u044f\u043d\u0438\u0435 \u043c\u043e\u0434\u0435\u043b\u0435\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:44.120246+00:00
---

# Слияние моделей - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelMergeAdd/

Merging

# Слияние моделей - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelMergeAdd предназначен для слияния двух моделей путем добавления ключевых патчей из одной модели в другую.

Копировать страницуКопировать страницу

Узел ModelMergeAdd предназначен для слияния двух моделей путем добавления ключевых патчей из одной модели в другую. Этот процесс включает клонирование первой модели и последующее применение патчей из второй модели, что позволяет объединить характеристики или поведение обеих моделей.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`модель1`| Первая модель, которая будет клонирована и в которую будут добавлены патчи из второй модели. Служит базовой моделью для процесса слияния.| `MODEL`  
`модель2`| Вторая модель, из которой извлекаются ключевые патчи и добавляются в первую модель. Вносит дополнительные характеристики или поведение в объединенную модель.| `MODEL`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`model`| Результат слияния двух моделей путем добавления ключевых патчей из второй модели в первую. Эта объединенная модель сочетает характеристики или поведение обеих моделей.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelMergeAdd/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelMergeAdd.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelMergeAdd)

[Сохранить только checkpoint изображения](https://docs.comfy.org/ru/built-in-nodes/ImageOnlyCheckpointSave)[Слияние блоков моделей](https://docs.comfy.org/ru/built-in-nodes/ModelMergeBlocks)
