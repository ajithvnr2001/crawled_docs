---
url: https://docs.comfy.org/ru/built-in-nodes/RemoveBackground/
title: \u0423\u0434\u0430\u043b\u0438\u0442\u044c \u0444\u043e\u043d - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:55.079282+00:00
---

# Удалить фон - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RemoveBackground/

Background Removal

# Удалить фон - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Remove Background создает маску переднего плана, которая отделяет основной объект от фона входного изображения.

Копировать страницуКопировать страницу

## Обзор

Узел Remove Background создает маску переднего плана, которая отделяет основной объект от фона входного изображения. Он использует модель удаления фона для анализа изображения и создания маски, выделяющей элементы переднего плана.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`bg_removal_model`| Модель удаления фона, используемая для создания маски| BACKGROUND_REMOVAL_MODEL| Да| N/A  
`изображение`| Входное изображение, из которого нужно удалить фон| IMAGE| Да| N/A  
`resolution`| Квадратный размер, до которого изображение масштабируется перед инференсом. Используйте размер, на котором обучалась модель, например 1024 для BiRefNet и 2048 для BiRefNet_HR. Дополнительный параметр (по умолчанию: 1024).| INT| Нет| от 256 до 4096 (шаг 32)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`mask`| Созданная маска переднего плана| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RemoveBackground/ru.md)

* * *

**Source fingerprint (SHA-256):** `d756a39e427266373464f98990c670891be3836ef851709574a00301f87fe0f6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RemoveBackground.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RemoveBackground)

[Регулировка контрастности](https://docs.comfy.org/ru/built-in-nodes/AdjustContrast)[Удаление дубликатов изображений](https://docs.comfy.org/ru/built-in-nodes/ImageDeduplication)
