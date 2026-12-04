---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerEulerAncestral/
title: \u0421\u044d\u043c\u043f\u043b\u0435\u0440 \u042d\u0439\u043b\u0435\u0440\u0430 (\u0410\u043d\u0430\u0441\u0442\u0440.) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:00.917764+00:00
---

# Сэмплер Эйлера (Анастр.) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerEulerAncestral/

Samplers

# Сэмплер Эйлера (Анастр.) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SamplerEulerAncestral создаёт сэмплер Euler Ancestral, который можно использовать во время генерации изображения.

Копировать страницуКопировать страницу

Узел SamplerEulerAncestral создаёт сэмплер Euler Ancestral, который можно использовать во время генерации изображения. Этот сэмплер сочетает интегрирование Эйлера с ancestral-сэмплированием, что добавляет определённую степень случайности на каждом шаге для получения разнообразных результатов. Узел позволяет регулировать величину применяемой случайности с помощью своих настроек.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`eta`| Управляет размером шага и стохастичностью процесса сэмплирования (по умолчанию: 1.0). Это расширенный параметр.| FLOAT| Да| 0.0 - 100.0  
`s_noise`| Управляет количеством шума, добавляемого во время сэмплирования (по умолчанию: 1.0). Это расширенный параметр.| FLOAT| Да| 0.0 - 100.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sampler`| Возвращает настроенный сэмплер Euler Ancestral, который можно использовать в конвейере сэмплирования.| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerEulerAncestral/ru.md)

* * *

**Source fingerprint (SHA-256):** `0d3c1f0ffe01eb6cc17fd53e743713f659218ec19001c670440472ae7d0d3887`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerEulerAncestral.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerEulerAncestral)

[SamplerER_SDE](https://docs.comfy.org/ru/built-in-nodes/SamplerER_SDE)[Сэмплер Эйлера (Анастр.) CFG++](https://docs.comfy.org/ru/built-in-nodes/SamplerEulerAncestralCFGPP)
