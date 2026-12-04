---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerLMS/
title: \u0421\u044d\u043c\u043f\u043b\u0435\u0440 LMS - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:01.659009+00:00
---

# Сэмплер LMS - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerLMS/

Samplers

# Сэмплер LMS - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SamplerLMS создает сэмплер на основе метода наименьших средних квадратов (LMS) для использования в диффузионных моделях.

Копировать страницуКопировать страницу

Узел SamplerLMS создает сэмплер на основе метода наименьших средних квадратов (LMS) для использования в диффузионных моделях. Он генерирует объект сэмплера, который можно использовать в процессе сэмплирования, позволяя управлять порядком алгоритма LMS для обеспечения численной устойчивости и точности.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`порядок`| Порядок алгоритма сэмплера LMS, который управляет точностью и устойчивостью численного метода (по умолчанию: 4). Этот параметр отображается в дополнительном разделе интерфейса узла.| INT| Да| 1 до 100  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sampler`| Настроенный объект сэмплера LMS, который можно использовать в конвейере сэмплирования| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerLMS/ru.md)

* * *

**Source fingerprint (SHA-256):** `3d59fbbd5b9b0bfa2ee3b384aca08855988d0b7a2a94d805f978b9dd7caa0f39`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerLMS.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerLMS)

[Сэмплер LCM Upscale](https://docs.comfy.org/ru/built-in-nodes/SamplerLCMUpscale)[SamplerSASolver](https://docs.comfy.org/ru/built-in-nodes/SamplerSASolver)
