---
url: https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoAlphaGen/
title: LTX Video AlphaGen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.042374+00:00
---

# LTX Video AlphaGen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoAlphaGen/

Video

# LTX Video AlphaGen - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Извлекает полутоновую альфа-матту, в которой передний план белый, покадрово соответствующую входному видео.

Копировать страницуКопировать страницу

Извлекает полутоновую альфа-матту, в которой передний план белый, покадрово соответствующую входному видео. Передайте матту в Get Video Components и Image To Mask, чтобы преобразовать её в маску. Аудио не сохраняется.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видео для создания матты, длительностью до 10 секунд и разрешением 3840x2160 в любой ориентации.| VIDEO| Да| -  
`сид`| Управляет тем, будет ли узел запускаться повторно; результаты недетерминированы независимо от seed. По умолчанию: 42.| INT| Нет| от 0 до 4294967295  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`matte`| Альфа-матта в виде видео: один кадр на каждый входной кадр, без аудио.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LtxApiVideoAlphaGen/ru.md)

* * *

**Source fingerprint (SHA-256):** `54a8304c2d092a736ad7fb86c8497aceda6340886beb81b6068a3de5a387a746`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LtxApiVideoAlphaGen.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LtxApiVideoAlphaGen)

[FLUX 3 Max: текст в видео](https://docs.comfy.org/ru/built-in-nodes/Flux3MaxTextToVideoNode)[LTX Video: перекадрирование](https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoReframe)
