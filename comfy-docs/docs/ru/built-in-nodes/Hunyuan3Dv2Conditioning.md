---
url: https://docs.comfy.org/ru/built-in-nodes/Hunyuan3Dv2Conditioning/
title: Hunyuan3Dv2Conditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:26.964802+00:00
---

# Hunyuan3Dv2Conditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Hunyuan3Dv2Conditioning/

Hunyuan 3d

# Hunyuan3Dv2Conditioning - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Hunyuan3Dv2Conditioning обрабатывает выходные данные CLIP vision для генерации данных кондиционирования для 3D-моделей.

Копировать страницуКопировать страницу

Узел Hunyuan3Dv2Conditioning обрабатывает выходные данные CLIP vision для генерации данных кондиционирования для 3D-моделей. Он извлекает эмбеддинги последнего скрытого состояния из выходных данных vision и создает пары положительного и отрицательного кондиционирования. Положительное кондиционирование использует фактические эмбеддинги, а отрицательное — нулевые эмбеддинги той же формы.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`выход_clip_vision`| Выход модели CLIP vision, содержащий визуальные эмбеддинги| CLIP_VISION_OUTPUT| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Положительные данные кондиционирования, содержащие эмбеддинги CLIP vision| CONDITIONING  
`negative`| Отрицательные данные кондиционирования, содержащие нулевые эмбеддинги, соответствующие по форме положительным эмбеддингам| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hunyuan3Dv2Conditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `114d23574a93bd31013fc909568023c143bba2e4ea75b35a0ebb808c19e83867`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Hunyuan3Dv2Conditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Hunyuan3Dv2Conditioning)

[Референсные изображения HiDream-O1](https://docs.comfy.org/ru/built-in-nodes/HiDreamO1ReferenceImages)[Hunyuan3Dv2ConditioningMultiView](https://docs.comfy.org/ru/built-in-nodes/Hunyuan3Dv2ConditioningMultiView)
