---
url: https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoSdrToHdr/
title: LTX Video: \u0438\u0437 SDR \u0432 HDR - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.148031+00:00
---

# LTX Video: из SDR в HDR - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoSdrToHdr/

Video

# LTX Video: из SDR в HDR - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Преобразует SDR-видео в 10-битное HDR-видео в BT.2020 с передаточной функцией HLG при том же разрешении.

Копировать страницуКопировать страницу

Преобразует SDR-видео в 10-битное HDR-видео в BT.2020 с передаточной функцией HLG при том же разрешении. Аудио не сохраняется.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| SDR-видео для преобразования, не более 3840x2160 в любой ориентации. До 273 кадров при 1080p, 193 кадров при 1440p и 65 кадров при 4K.| VIDEO| Да| -  
`сид`| Управляет тем, будет ли узел запускаться повторно; результаты недетерминированы независимо от seed. По умолчанию: 42.| INT| Нет| от 0 до 4294967295  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Преобразованное 10-битное HDR-видео без аудио.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LtxApiVideoSdrToHdr/ru.md)

* * *

**Source fingerprint (SHA-256):** `e5c0ef901f504a9477f042b4aef24935f4b85da52ccfaddfc764e9efec490915`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LtxApiVideoSdrToHdr.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LtxApiVideoSdrToHdr)

[LTX Video: перекадрирование](https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoReframe)[LTX Video: увеличение разрешения](https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoUpscale)
