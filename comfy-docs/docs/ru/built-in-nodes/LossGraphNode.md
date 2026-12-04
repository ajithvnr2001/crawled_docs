---
url: https://docs.comfy.org/ru/built-in-nodes/LossGraphNode/
title: \u041f\u043e\u0441\u0442\u0440\u043e\u0438\u0442\u044c \u0433\u0440\u0430\u0444\u0438\u043a \u043f\u043e\u0442\u0435\u0440\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.787752+00:00
---

# Построить график потерь - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LossGraphNode/

Training

# Построить график потерь - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

LossGraphNode создаёт линейный график значений потерь при обучении по шагам обучения и отображает его как изображение предпросмотра.

Копировать страницуКопировать страницу

LossGraphNode создаёт линейный график значений потерь при обучении по шагам обучения и отображает его как изображение предпросмотра. Он считывает значения потерь из узла обучения, строит их на графике с подписанными осями и минимальным/максимальным значением потерь и возвращает график в виде изображения предпросмотра в пользовательском интерфейсе. Этот узел помечен как экспериментальный и является выходным узлом.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`потери`| Карта потерь из узла обучения. Она должна содержать ключ `loss` со списком числовых значений потерь.| LOSS_MAP| Да| -  
`префикс_имени_файла`| Префикс для сохраняемого изображения графика потерь. (по умолчанию: “loss_graph”)| STRING| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`ui.images`| Сгенерированное изображение графика потерь, отображаемое в виде предпросмотра.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LossGraphNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b1f0b72a03d4ce2d9461fc6e312bd1e847455f7dd5227667876a945494ea8cdb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LossGraphNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LossGraphNode)

[Загрузить обучающий набор данных](https://docs.comfy.org/ru/built-in-nodes/LoadTrainingDataset)[Создать обучающий датасет](https://docs.comfy.org/ru/built-in-nodes/MakeTrainingDataset)
