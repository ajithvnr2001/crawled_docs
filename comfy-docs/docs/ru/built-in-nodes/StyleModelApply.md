---
url: https://docs.comfy.org/ru/built-in-nodes/StyleModelApply/
title: \u041f\u0440\u0438\u043c\u0435\u043d\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c \u0441\u0442\u0438\u043b\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.144301+00:00
---

# Применить модель стиля - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StyleModelApply/

Conditioning

# Применить модель стиля - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел применяет модель стиля к заданному кондиционированию, улучшая или изменяя его стиль на основе выходных данных модели CLIP vision.

Копировать страницуКопировать страницу

Этот узел применяет модель стиля к заданному кондиционированию, улучшая или изменяя его стиль на основе выходных данных модели CLIP vision. Он интегрирует кондиционирование модели стиля в существующее кондиционирование, обеспечивая плавное смешение стилей в процессе генерации.

## Входы

### Обязательные

Параметр| Описание| Тип Comfy  
---|---|---  
`кондиционирование`| Исходные данные кондиционирования, к которым будет применено кондиционирование модели стиля. Имеет решающее значение для определения базового контекста или стиля, который будет улучшен или изменен.| `CONDITIONING`  
`модель_стиля`| Модель стиля, используемая для генерации нового кондиционирования на основе выходных данных модели CLIP vision. Играет ключевую роль в определении нового применяемого стиля.| `STYLE_MODEL`  
`выход_clip_vision`| Выходные данные модели CLIP vision, которые используются моделью стиля для генерации нового кондиционирования. Обеспечивает визуальный контекст, необходимый для применения стиля.| `CLIP_VISION_OUTPUT`  
  
## Выходы

Параметр| Описание| Тип Comfy  
---|---|---  
`кондиционирование`| Улучшенное или измененное кондиционирование, включающее выходные данные модели стиля. Представляет собой финальное стилизованное кондиционирование, готовое к дальнейшей обработке или генерации.| `CONDITIONING`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StyleModelApply/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StyleModelApply.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StyleModelApply)

[Применить SeedVR2 Conditioning](https://docs.comfy.org/ru/built-in-nodes/SeedVR2Conditioning)[T5TokenizerOptions](https://docs.comfy.org/ru/built-in-nodes/T5TokenizerOptions)
