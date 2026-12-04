---
url: https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoUpscale/
title: LTX Video: \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.259583+00:00
---

# LTX Video: увеличение разрешения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoUpscale/

Video

# LTX Video: увеличение разрешения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Увеличивает разрешение видео до 1080p, 4K или 8K, сохраняя его соотношение сторон, частоту кадров и аудио.

Копировать страницуКопировать страницу

Увеличивает разрешение видео до 1080p, 4K или 8K, сохраняя его соотношение сторон, частоту кадров и аудио.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видео для увеличения разрешения, с короткой стороной не менее 480 пикселей и размером не более 7680x4320 в любой ориентации. До 2401 кадра для 1080p, 601 кадра для 4K и 241 кадра для 8K.| VIDEO| Да| -  
`разрешение`| Выходной размер: максимально возможный, помещающийся в 1920x1080, 3840x2160 или 7680x4320, с поворотом для портретных видео. По умолчанию: `"4k"`.| COMBO| Да| `"1080p"`  
`"4k"`  
`"8k"`  
`сид`| Управляет тем, будет ли узел запускаться повторно; результаты недетерминированы независимо от seed. По умолчанию: 42.| INT| Нет| от 0 до 4294967295  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Видео с увеличенным разрешением и сохранённым аудио.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LtxApiVideoUpscale/ru.md)

* * *

**Source fingerprint (SHA-256):** `e9b3b760365568ab2f6572c5f4f28758d67c4f5795fc39716ed4f648aafef80e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LtxApiVideoUpscale.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LtxApiVideoUpscale)

[LTX Video: из SDR в HDR](https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoSdrToHdr)[VEED Очистка аудио (в видео)](https://docs.comfy.org/ru/built-in-nodes/VeedCleanVideoAudioNode)
