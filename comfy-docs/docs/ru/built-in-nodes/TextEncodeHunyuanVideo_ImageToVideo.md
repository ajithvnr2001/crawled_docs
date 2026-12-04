---
url: https://docs.comfy.org/ru/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo/
title: TextEncodeHunyuanVideo_ImageToVideo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:11.521308+00:00
---

# TextEncodeHunyuanVideo_ImageToVideo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo/

Hunyuan Video

# TextEncodeHunyuanVideo_ImageToVideo - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел TextEncodeHunyuanVideoImageToVideo создаёт данные кондиционирования для генерации видео из изображения

Копировать страницуКопировать страницу

Узел TextEncodeHunyuanVideo_ImageToVideo создаёт данные кондиционирования для генерации видео из изображения, объединяя текстовый промпт с визуальной информацией из эталонного изображения. Для обработки текста и эмбеддингов изображения из выхода модели CLIP vision используется модель CLIP, после чего генерируются токены, смешивающие эти два источника в соответствии с настройкой `image_interleave`.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP, используемая для токенизации и кодирования.| CLIP| Да| -  
`выход clip_vision`| Визуальные эмбеддинги из модели CLIP vision, которые предоставляют контекст изображения для эталонного изображения.| CLIP_VISION_OUTPUT| Да| -  
`подсказка`| Текстовое описание для управления генерацией видео. Поддерживает многострочный ввод и динамические промпты. Промпт форматируется с помощью шаблона, который предлагает модели описать видео на основе эталонного изображения, охватывая такие аспекты, как основное содержание, детали объектов, действия, фон и ракурсы камеры.| STRING| Да| -  
`перемежение изображения`| Насколько изображение влияет на результат по сравнению с текстовым промптом. Большее значение означает большее влияние текстового промпта. (по умолчанию: 2)| INT| Да| 1-512  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Данные кондиционирования, объединяющие текстовую и визуальную информацию для генерации видео.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TextEncodeHunyuanVideo_ImageToVideo/ru.md)

* * *

**Source fingerprint (SHA-256):** `016b87ead6f7a6ca61eff220e57f59252018cc78e80ec8cff5b83223b8f90f73`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo)

[HunyuanVideo15SuperResolution](https://docs.comfy.org/ru/built-in-nodes/HunyuanVideo15SuperResolution)[Кондиционирование PixToPix](https://docs.comfy.org/ru/built-in-nodes/InstructPixToPixConditioning)
