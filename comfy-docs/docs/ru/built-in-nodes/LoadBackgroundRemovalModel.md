---
url: https://docs.comfy.org/ru/built-in-nodes/LoadBackgroundRemovalModel/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c \u0443\u0434\u0430\u043b\u0435\u043d\u0438\u044f \u0444\u043e\u043d\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.069992+00:00
---

# Загрузить модель удаления фона - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadBackgroundRemovalModel/

Loaders

# Загрузить модель удаления фона - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Загружает модель удаления фона из файла.

Копировать страницуКопировать страницу

Загружает модель удаления фона из файла. Этот узел подготавливает модель, чтобы её могли использовать другие узлы для удаления фона с изображений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`bg_removal_name`| Модель, используемая для удаления фона с изображений. Выберите из списка доступных файлов моделей удаления фона.| COMBO| Да| Список доступных файлов моделей (в алфавитном порядке)  
  
Примечание: Если выбранный файл не содержит допустимую модель удаления фона, узел вызывает RuntimeError.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`bg_model`| Загруженная модель удаления фона, готовая к использованию другими узлами для обработки изображений.| BACKGROUND_REMOVAL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadBackgroundRemovalModel/ru.md)

* * *

**Source fingerprint (SHA-256):** `76f6536eae849a8b63f46f11c6afcf8c89774e4e89a5976e051253acc6108bcc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadBackgroundRemovalModel.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadBackgroundRemovalModel)

[Загрузить модель увеличения latent](https://docs.comfy.org/ru/built-in-nodes/LatentUpscaleModelLoader)[Загрузить Depth Anything 3](https://docs.comfy.org/ru/built-in-nodes/LoadDA3Model)
