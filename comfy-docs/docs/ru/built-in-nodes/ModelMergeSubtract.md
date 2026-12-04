---
url: https://docs.comfy.org/ru/built-in-nodes/ModelMergeSubtract/
title: \u0412\u044b\u0447\u0438\u0442\u0430\u043d\u0438\u0435 \u043c\u043e\u0434\u0435\u043b\u0435\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:45.522537+00:00
---

# Вычитание моделей - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelMergeSubtract/

Merging

# Вычитание моделей - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для продвинутых операций слияния моделей, в частности для вычитания параметров одной модели из другой на основе заданного множителя.

Копировать страницуКопировать страницу

Этот узел предназначен для продвинутых операций слияния моделей, в частности для вычитания параметров одной модели из другой на основе заданного множителя. Он позволяет настраивать поведение моделей, регулируя влияние параметров одной модели на другую, что облегчает создание новых гибридных моделей.

## Входы

Параметр| Описание| Тип данных  
---|---|---  
`модель1`| Базовая модель, из которой будут вычитаться параметры.| `MODEL`  
`модель2`| Модель, параметры которой будут вычитаться из базовой модели.| `MODEL`  
`множитель`| Значение с плавающей точкой, которое масштабирует эффект вычитания для параметров базовой модели.| `FLOAT`  
  
## Выходы

Параметр| Описание| Тип данных  
---|---|---  
`model`| Результирующая модель после вычитания параметров одной модели из другой, масштабированных множителем.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelMergeSubtract/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelMergeSubtract.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelMergeSubtract)

[Простое слияние моделей](https://docs.comfy.org/ru/built-in-nodes/ModelMergeSimple)[Сохранить модель](https://docs.comfy.org/ru/built-in-nodes/ModelSave)
