---
url: https://docs.comfy.org/ru/built-in-nodes/AdjustContrast/
title: \u0420\u0435\u0433\u0443\u043b\u0438\u0440\u043e\u0432\u043a\u0430 \u043a\u043e\u043d\u0442\u0440\u0430\u0441\u0442\u043d\u043e\u0441\u0442\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:04.949334+00:00
---

# Регулировка контрастности - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AdjustContrast/

Adjustments

# Регулировка контрастности - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Adjust Contrast регулирует контраст входного изображения, масштабируя разницу между светлыми и тёмными областями вокруг середины цветового диапазона.

Копировать страницуКопировать страницу

Узел Adjust Contrast регулирует контраст входного изображения, масштабируя разницу между светлыми и тёмными областями вокруг середины цветового диапазона. Коэффициент 1.0 оставляет изображение без изменений, значения ниже 1.0 уменьшают контраст, а значения выше 1.0 увеличивают контраст.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Входное изображение, для которого требуется отрегулировать контраст.| IMAGE| Да| -  
`коэффициент`| Коэффициент контраста. 1.0 — без изменений, <1.0 — меньше контраста, >1.0 — больше контраста. (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 2.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`изображения`| Результирующее изображение с отрегулированным контрастом. Значения пикселей ограничены диапазоном 0.0–1.0. Если входное изображение имеет альфа-канал, этот канал сохраняется без изменений.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AdjustContrast/ru.md)

* * *

**Source fingerprint (SHA-256):** `489f840cc3d98339a5cf7b55e9179c60878c58b2f992740796c7d49642e05932`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AdjustContrast.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AdjustContrast)

[Регулировка яркости](https://docs.comfy.org/ru/built-in-nodes/AdjustBrightness)[Удалить фон](https://docs.comfy.org/ru/built-in-nodes/RemoveBackground)
