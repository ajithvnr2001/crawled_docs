---
url: https://docs.comfy.org/ru/built-in-nodes/NAGuidance/
title: \u041d\u043e\u0440\u043c\u0430\u043b\u0438\u0437\u043e\u0432\u0430\u043d\u043d\u043e\u0435 \u0443\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u0432\u043d\u0438\u043c\u0430\u043d\u0438\u0435\u043c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.398696+00:00
---

# Нормализованное управление вниманием - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/NAGuidance/

Guidance

# Нормализованное управление вниманием - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел NAGuidance применяет нормализованное управление вниманием (Normalized Attention Guidance) к модели.

Копировать страницуКопировать страницу

Узел NAGuidance применяет нормализованное управление вниманием (Normalized Attention Guidance) к модели. Эта техника позволяет использовать негативные промпты с дистиллированными или schnell-моделями, модифицируя механизм внимания модели во время процесса сэмплирования, чтобы направлять генерацию в сторону от нежелательных концепций.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, к которой применяется нормализованное управление вниманием.| MODEL| Да| -  
`nag_scale`| Коэффициент масштаба управления. Более высокие значения сильнее отталкивают генерацию от негативного промпта. (по умолчанию: 5.0)| FLOAT| Да| 0.0 - 50.0  
`nag_alpha`| Коэффициент смешивания для нормализованного внимания. Значение 1.0 полностью заменяет исходное внимание, а 0.0 не оказывает эффекта. (по умолчанию: 0.5)| FLOAT| Да| 0.0 - 1.0  
`nag_tau`| Масштабный коэффициент, используемый для ограничения отношения нормализации. (по умолчанию: 1.5)| FLOAT| Да| 1.0 - 10.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Пропатченная модель с включенным нормализованным управлением вниманием.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/NAGuidance/ru.md)

* * *

**Source fingerprint (SHA-256):** `42b4d601312dcbb1c934c6a79bbb5e9fd6598fa5f32b18f5c0affcb596672cba`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/NAGuidance.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/NAGuidance)

[LTXV Spatio-Temporal Guidance (STG)](https://docs.comfy.org/ru/built-in-nodes/LTXVSpatioTemporalGuidance)[Пропустить руководство по слоям DiT](https://docs.comfy.org/ru/built-in-nodes/SkipLayerGuidanceDiT)
