---
url: https://docs.comfy.org/ru/built-in-nodes/UNetTemporalAttentionMultiply/
title: \u0423\u043c\u043d\u043e\u0436\u0435\u043d\u0438\u0435 \u0432\u0440\u0435\u043c\u0435\u043d\u043d\u043e\u0433\u043e \u0432\u043d\u0438\u043c\u0430\u043d\u0438\u044f UNet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:16.921743+00:00
---

# Умножение временного внимания UNet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/UNetTemporalAttentionMultiply/

Attention Experiments

# Умножение временного внимания UNet - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел UNetTemporalAttentionMultiply применяет коэффициенты умножения к различным типам механизмов внимания во временной модели UNet.

Копировать страницуКопировать страницу

Узел UNetTemporalAttentionMultiply применяет коэффициенты умножения к различным типам механизмов внимания во временной модели UNet. Он изменяет модель, регулируя веса слоев самовнимания и перекрестного внимания, различая структурные и временные компоненты. Это позволяет точно настраивать степень влияния каждого типа внимания на выходные данные модели.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Входная модель для модификации с помощью множителей внимания| MODEL| Да| -  
`самоструктурный`| Множитель для структурных компонентов самовнимания (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`самовременный`| Множитель для временных компонентов самовнимания (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`кросс-структурный`| Множитель для структурных компонентов перекрестного внимания (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
`кросс-временной`| Множитель для временных компонентов перекрестного внимания (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 10.0  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`модель`| Модифицированная модель с отрегулированными весами внимания| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/UNetTemporalAttentionMultiply/ru.md)

* * *

**Source fingerprint (SHA-256):** `98d62fb28a0cdf62154ae4e0b672b3a7bcb9ed61186a164a43992263c1f9439a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/UNetTemporalAttentionMultiply.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/UNetTemporalAttentionMultiply)

[Умножение самовнимания UNet](https://docs.comfy.org/ru/built-in-nodes/UNetSelfAttentionMultiply)[StableCascade_Суперразрешение Controlnet](https://docs.comfy.org/ru/built-in-nodes/StableCascade_SuperResolutionControlnet)
