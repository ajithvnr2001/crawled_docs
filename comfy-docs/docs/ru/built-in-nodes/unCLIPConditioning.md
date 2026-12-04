---
url: https://docs.comfy.org/ru/built-in-nodes/unCLIPConditioning/
title: unCLIP \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:24.068959+00:00
---

# unCLIP кондиционирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/unCLIPConditioning/

Conditioning

# unCLIP кондиционирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для интеграции выходных данных CLIP vision в процесс кондиционирования

Копировать страницуКопировать страницу

Этот узел предназначен для интеграции выходных данных CLIP vision в процесс кондиционирования, регулируя влияние этих выходных данных на основе заданных параметров силы и шумового увеличения. Он обогащает кондиционирование визуальным контекстом, улучшая процесс генерации.

## Входы

Параметр| Описание| Comfy dtype  
---|---|---  
`условие`| Базовые данные кондиционирования, к которым будут добавлены выходные данные CLIP vision, служащие основой для дальнейших модификаций.| `CONDITIONING`  
`выход_clip_vision`| Выходные данные модели CLIP vision, предоставляющие визуальный контекст, который интегрируется в кондиционирование.| `CLIP_VISION_OUTPUT`  
`сила`| Определяет интенсивность влияния выходных данных CLIP vision на кондиционирование.| `FLOAT`  
`аугментация_шума`| Указывает уровень шумового увеличения, применяемого к выходным данным CLIP vision перед их интеграцией в кондиционирование.| `FLOAT`  
  
## Выходы

Параметр| Описание| Comfy dtype  
---|---|---  
`условие`| Обогащенные данные кондиционирования, теперь содержащие интегрированные выходные данные CLIP vision с примененными силой и шумовым увеличением.| `CONDITIONING`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/unCLIPConditioning/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/unCLIPConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/unCLIPConditioning)

[T5TokenizerOptions](https://docs.comfy.org/ru/built-in-nodes/T5TokenizerOptions)[MOSS-Image: управление цветом/глубиной](https://docs.comfy.org/ru/built-in-nodes/MOSSImageControl)
