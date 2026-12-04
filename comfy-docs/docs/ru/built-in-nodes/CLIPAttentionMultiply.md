---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPAttentionMultiply/
title: \u0423\u043c\u043d\u043e\u0436\u0435\u043d\u0438\u0435 \u0432\u043d\u0438\u043c\u0430\u043d\u0438\u044f CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.052689+00:00
---

# Умножение внимания CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPAttentionMultiply/

Attention Experiments

# Умножение внимания CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CLIPAttentionMultiply позволяет настраивать механизм внимания в моделях CLIP путем применения коэффициентов умножения к различным компонентам слоев

Копировать страницуКопировать страницу

Узел `CLIPAttentionMultiply` позволяет настраивать механизм внимания в моделях CLIP путем применения коэффициентов умножения к различным компонентам слоев самовнимания. Он работает, изменяя веса и смещения проекций запросов, ключей, значений и выходных данных в механизме внимания модели CLIP. Этот экспериментальный узел создает модифицированную копию входной модели CLIP с примененными указанными коэффициентами масштабирования.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP для модификации| CLIP| Да| -  
`q`| Коэффициент умножения для весов и смещений проекции запросов (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 10.0  
`k`| Коэффициент умножения для весов и смещений проекции ключей (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 10.0  
`v`| Коэффициент умножения для весов и смещений проекции значений (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 10.0  
`выход`| Коэффициент умножения для весов и смещений выходной проекции (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 10.0  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`CLIP`| Возвращает модифицированную модель CLIP с примененными указанными коэффициентами масштабирования внимания| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPAttentionMultiply/ru.md)

* * *

**Source fingerprint (SHA-256):** `43dab83ecfc928f3359eb7560658f43235bf3faa62c81084a2b4f482e3a4638f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPAttentionMultiply.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPAttentionMultiply)

[Среднее кондиционирование](https://docs.comfy.org/ru/built-in-nodes/ConditioningAverage)[Умножение перекрёстного внимания UNet](https://docs.comfy.org/ru/built-in-nodes/UNetCrossAttentionMultiply)
