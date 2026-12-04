---
url: https://docs.comfy.org/ru/built-in-nodes/ModelMergeSimple/
title: \u041f\u0440\u043e\u0441\u0442\u043e\u0435 \u0441\u043b\u0438\u044f\u043d\u0438\u0435 \u043c\u043e\u0434\u0435\u043b\u0435\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:45.418146+00:00
---

# Простое слияние моделей - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelMergeSimple/

Merging

# Простое слияние моделей - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelMergeSimple предназначен для слияния двух моделей путем смешивания их параметров на основе заданного коэффициента.

Копировать страницуКопировать страницу

Узел ModelMergeSimple предназначен для слияния двух моделей путем смешивания их параметров на основе заданного коэффициента. Этот узел упрощает создание гибридных моделей, объединяющих сильные стороны или характеристики обеих входных моделей. Параметр `ratio` определяет коэффициент смешивания между двумя моделями. Когда это значение равно 1, выходная модель на 100% состоит из `model1`, а когда это значение равно 0, выходная модель на 100% состоит из `model2`.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`модель1`| Первая модель для слияния. Служит базовой моделью, на которую накладываются патчи из второй модели.| `MODEL`  
`модель2`| Вторая модель, чьи патчи накладываются на первую модель с учетом заданного коэффициента.| `MODEL`  
`соотношение`| Когда это значение равно 1, выходная модель на 100% состоит из `модель1`, а когда это значение равно 0, выходная модель на 100% состоит из `модель2`.| `FLOAT`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`model`| Результирующая объединенная модель, включающая элементы обеих входных моделей в соответствии с заданным коэффициентом.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelMergeSimple/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelMergeSimple.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelMergeSimple)

[Слияние блоков моделей](https://docs.comfy.org/ru/built-in-nodes/ModelMergeBlocks)[Вычитание моделей](https://docs.comfy.org/ru/built-in-nodes/ModelMergeSubtract)
