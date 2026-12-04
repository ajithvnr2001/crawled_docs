---
url: https://docs.comfy.org/ru/built-in-nodes/BriaTransparentVideoBackground/
title: Bria \u0423\u0434\u0430\u043b\u0435\u043d\u0438\u0435 \u0444\u043e\u043d\u0430 \u0432\u0438\u0434\u0435\u043e (\u043f\u0440\u043e\u0437\u0440\u0430\u0447\u043d\u044b\u0439) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:08.914678+00:00
---

# Bria Удаление фона видео (прозрачный) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BriaTransparentVideoBackground/

Bria

# Bria Удаление фона видео (прозрачный) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел удаляет фон из видео с помощью ИИ-сервиса Bria и выводит кадры с вырезанным фоном вместе с альфа-маской.

Копировать страницуКопировать страницу

Этот узел удаляет фон из видео с помощью ИИ-сервиса Bria и выводит кадры с вырезанным фоном вместе с альфа-маской. Подключите оба выхода к узлу композитинга или подайте их на узел Save WEBM, чтобы записать видео с прозрачностью.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`видео`| Входное видео для обработки. Длительность видео не должна превышать 60 секунд.| VIDEO| Да| -  
`seed`| Seed управляет тем, должен ли узел выполняться заново; результаты недетерминированы независимо от seed (по умолчанию: 0)| INT| Да| 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`изображения`| Кадры видео с удалённым фоном в виде RGB-изображений в диапазоне от 0.0 до 1.0| IMAGE  
`маска`| Альфа-маска для кадров видео, согласно соглашению Load Image, где 1 означает прозрачность| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaTransparentVideoBackground/ru.md)

* * *

**Source fingerprint (SHA-256):** `536bd52af29218d2a342086e92799d3d9310da5ae5cbf02d705ba7503a4d73c8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BriaTransparentVideoBackground.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BriaTransparentVideoBackground)

[Bria Удалить фон видео](https://docs.comfy.org/ru/built-in-nodes/BriaRemoveVideoBackground)[Bria Video Eraser](https://docs.comfy.org/ru/built-in-nodes/BriaVideoEraser)
