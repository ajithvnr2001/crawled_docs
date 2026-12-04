---
url: https://docs.comfy.org/ru/built-in-nodes/ImageAddNoise/
title: ImageAddNoise - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:27.948910+00:00
---

# ImageAddNoise - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageAddNoise/

Filters

# ImageAddNoise - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageAddNoise добавляет случайный шум к входному изображению.

Копировать страницуКопировать страницу

Узел ImageAddNoise добавляет случайный шум к входному изображению. Он использует заданное случайное зерно (seed) для генерации согласованных шумовых паттернов и позволяет управлять интенсивностью эффекта шума. Результирующее изображение сохраняет те же размеры, что и входное, но с добавленной визуальной текстурой.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение, к которому будет добавлен шум| IMAGE| Да| -  
`сид`| Случайное зерно, используемое для создания шума (по умолчанию: 0). Этот параметр поддерживает функциональность “control after generate”.| INT| Да| 0 до 18446744073709551615  
`сила`| Управляет интенсивностью эффекта шума (по умолчанию: 0.5, шаг: 0.01)| FLOAT| Да| 0.0 до 1.0  
  
**Примечание:** Значения шума добавляются к изображению, а результат ограничивается диапазоном 0.0–1.0. Если входное изображение имеет альфа-канал (4 канала), исходный альфа-канал сохраняется без изменений — шум применяется только к цветовым каналам.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Выходное изображение с добавленным шумом| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageAddNoise/ru.md)

* * *

**Source fingerprint (SHA-256):** `e6b9815e7c075c7ee97c924c22a92dfef6d9c65b97b6e65b0f9e1c96628f39f2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageAddNoise.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageAddNoise)

[ColorTransfer](https://docs.comfy.org/ru/built-in-nodes/ColorTransfer)[Смешивание изображений](https://docs.comfy.org/ru/built-in-nodes/ImageBlend)
