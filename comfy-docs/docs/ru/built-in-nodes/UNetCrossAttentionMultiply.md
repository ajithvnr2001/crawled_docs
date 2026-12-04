---
url: https://docs.comfy.org/ru/built-in-nodes/UNetCrossAttentionMultiply/
title: \u0423\u043c\u043d\u043e\u0436\u0435\u043d\u0438\u0435 \u043f\u0435\u0440\u0435\u043a\u0440\u0451\u0441\u0442\u043d\u043e\u0433\u043e \u0432\u043d\u0438\u043c\u0430\u043d\u0438\u044f UNet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:16.809488+00:00
---

# Умножение перекрёстного внимания UNet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/UNetCrossAttentionMultiply/

Attention Experiments

# Умножение перекрёстного внимания UNet - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел UNetCrossAttentionMultiply применяет коэффициенты умножения к механизму перекрестного внимания в модели UNet.

Копировать страницуКопировать страницу

Узел UNetCrossAttentionMultiply применяет коэффициенты умножения к механизму перекрестного внимания в модели UNet. Он позволяет масштабировать компоненты запроса, ключа, значения и вывода слоев перекрестного внимания для экспериментов с различными режимами и эффектами внимания.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель UNet для модификации коэффициентами масштабирования внимания| MODEL| Да| -  
`q`| Коэффициент масштабирования для компонентов запроса в перекрестном внимании (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`k`| Коэффициент масштабирования для компонентов ключа в перекрестном внимании (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`v`| Коэффициент масштабирования для компонентов значения в перекрестном внимании (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`выход`| Коэффициент масштабирования для компонентов вывода в перекрестном внимании (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`модель`| Модифицированная модель UNet с масштабированными компонентами перекрестного внимания| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/UNetCrossAttentionMultiply/ru.md)

* * *

**Source fingerprint (SHA-256):** `2623858c11e93ab5952194670c9e4ea74bba4e2ea32089540665eea361dc1491`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/UNetCrossAttentionMultiply.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/UNetCrossAttentionMultiply)

[Умножение внимания CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPAttentionMultiply)[Умножение самовнимания UNet](https://docs.comfy.org/ru/built-in-nodes/UNetSelfAttentionMultiply)
