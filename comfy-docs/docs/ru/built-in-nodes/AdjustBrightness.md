---
url: https://docs.comfy.org/ru/built-in-nodes/AdjustBrightness/
title: \u0420\u0435\u0433\u0443\u043b\u0438\u0440\u043e\u0432\u043a\u0430 \u044f\u0440\u043a\u043e\u0441\u0442\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.197813+00:00
---

# Регулировка яркости - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AdjustBrightness/

Adjustments

# Регулировка яркости - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Adjust Brightness изменяет яркость изображения.

Копировать страницуКопировать страницу

Узел Adjust Brightness изменяет яркость изображения. Он умножает цветовые значения изображения на `factor` и удерживает результат в допустимом диапазоне от 0.0 до 1.0. Коэффициент 1.0 оставляет изображение без изменений, значения ниже 1.0 делают его темнее, а значения выше 1.0 — ярче.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Входное изображение для корректировки. Принимает одно изображение или пакет изображений.| IMAGE| Да| -  
`коэффициент`| Коэффициент яркости. 1.0 = без изменений, <1.0 = темнее, >1.0 = ярче. (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 2.0  
  
Примечание: Если входное изображение имеет альфа-канал (RGBA), корректируются только цветовые каналы. Альфа-канал копируется из входа без изменений, так как он хранит прозрачность, а не цвет.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`изображения`| Выходное изображение с скорректированной яркостью. Если входное изображение имеет альфа-канал, значения альфа остаются без изменений.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AdjustBrightness/ru.md)

* * *

**Source fingerprint (SHA-256):** `64c1499d16deb5922fa63538182cd227e8f2ba9ded5962064ce9f228a0f4a163`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AdjustBrightness.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AdjustBrightness)

[Скомпилировать модель Torch](https://docs.comfy.org/ru/built-in-nodes/TorchCompileModel)[Регулировка контрастности](https://docs.comfy.org/ru/built-in-nodes/AdjustContrast)
