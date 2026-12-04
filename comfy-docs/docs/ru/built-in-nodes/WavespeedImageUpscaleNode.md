---
url: https://docs.comfy.org/ru/built-in-nodes/WavespeedImageUpscaleNode/
title: WaveSpeed \u0410\u043f\u0441\u043a\u0435\u0439\u043b \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:23.580504+00:00
---

# WaveSpeed Апскейл Изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/WavespeedImageUpscaleNode/

Wavespeed

# WaveSpeed Апскейл Изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел WaveSpeed Image Upscale использует внешний AI-сервис для повышения разрешения и качества изображения.

Копировать страницуКопировать страницу

Узел WaveSpeed Image Upscale использует внешний AI-сервис для повышения разрешения и качества изображения. Он принимает одно входное изображение и увеличивает его до более высокого целевого разрешения, например 2K, 4K или 8K, создавая более чёткий и детализированный результат.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель AI для увеличения разрешения. “SeedVR2” и “Ultimate” предлагают разные уровни качества и ценообразования.| STRING| Да| `"SeedVR2"`  
`"Ultimate"`  
`изображение`| Входное изображение для увеличения разрешения.| IMAGE| Да|   
`целевое_разрешение`| Желаемое выходное разрешение для увеличенного изображения.| STRING| Да| `"2K"`  
`"4K"`  
`"8K"`  
  
**Примечание:** Этот узел требует ровно одно входное изображение. Передача пакета изображений приведёт к ошибке.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Увеличенное выходное изображение с высоким разрешением.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/WavespeedImageUpscaleNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b14056f981f6e34c67d8126391acc11878f92f5f406559afbac803c86da42bcc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/WavespeedImageUpscaleNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/WavespeedImageUpscaleNode)

[Wan Текст в изображение](https://docs.comfy.org/ru/built-in-nodes/WanTextToImageApi)[Управляемое удаление фона Bria](https://docs.comfy.org/ru/built-in-nodes/BriaGuidedRemoveBackground)
