---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningZeroOut/
title: \u041e\u0431\u043d\u0443\u043b\u0435\u043d\u0438\u0435 \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:15.122660+00:00
---

# Обнуление кондиционирования - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningZeroOut/

Transform

# Обнуление кондиционирования - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнуляет определённые элементы внутри структуры данных conditioning, эффективно нейтрализуя их влияние на последующие этапы обработки.

Копировать страницуКопировать страницу

Этот узел обнуляет определённые элементы внутри структуры данных conditioning, эффективно нейтрализуя их влияние на последующие этапы обработки. Он предназначен для продвинутых операций с conditioning, где требуется прямое манипулирование внутренним представлением conditioning.

## Входные параметры

Параметр| Описание| Comfy dtype  
---|---|---  
`CONDITIONING`| Структура данных conditioning, подлежащая изменению. Этот узел обнуляет элементы ‘pooled_output’ в каждой записи conditioning, если они присутствуют.| CONDITIONING  
  
## Выходные параметры

Параметр| Описание| Comfy dtype  
---|---|---  
`CONDITIONING`| Изменённая структура данных conditioning, в которой элементы ‘pooled_output’ обнулены, где это применимо.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningZeroOut/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningZeroOut.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningZeroOut)

[Установить диапазон временных шагов кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetTimestepRange)[Кондиционирование Pixal3D](https://docs.comfy.org/ru/built-in-nodes/Pixal3DConditioning)
