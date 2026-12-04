---
url: https://docs.comfy.org/ru/built-in-nodes/UNetSelfAttentionMultiply/
title: \u0423\u043c\u043d\u043e\u0436\u0435\u043d\u0438\u0435 \u0441\u0430\u043c\u043e\u0432\u043d\u0438\u043c\u0430\u043d\u0438\u044f UNet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:16.862565+00:00
---

# Умножение самовнимания UNet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/UNetSelfAttentionMultiply/

Attention Experiments

# Умножение самовнимания UNet - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел UNetSelfAttentionMultiply применяет коэффициенты умножения к компонентам запроса (query), ключа (key)

Копировать страницуКопировать страницу

Узел UNetSelfAttentionMultiply применяет коэффициенты умножения к компонентам запроса (query), ключа (key), значения (value) и выхода (output) механизма самовнимания в модели UNet. Он позволяет масштабировать различные части вычисления внимания для экспериментов с тем, как веса внимания влияют на поведение модели.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель UNet для модификации коэффициентами масштабирования внимания| MODEL| Да| -  
`q`| Коэффициент умножения для компонента запроса (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`k`| Коэффициент умножения для компонента ключа (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`v`| Коэффициент умножения для компонента значения (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`выход`| Коэффициент умножения для компонента выхода (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Модифицированная модель UNet с масштабированными компонентами внимания| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/UNetSelfAttentionMultiply/ru.md)

* * *

**Source fingerprint (SHA-256):** `ee6328c6cba44d30d2e219a2af04bb3d3d9adeaabb959a46f87b3b299dfe2f43`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/UNetSelfAttentionMultiply.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/UNetSelfAttentionMultiply)

[Умножение перекрёстного внимания UNet](https://docs.comfy.org/ru/built-in-nodes/UNetCrossAttentionMultiply)[Умножение временного внимания UNet](https://docs.comfy.org/ru/built-in-nodes/UNetTemporalAttentionMultiply)
