---
url: https://docs.comfy.org/ru/built-in-nodes/LatentUpscaleModelLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u044f latent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.528083+00:00
---

# Загрузить модель увеличения latent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentUpscaleModelLoader/

Loaders

# Загрузить модель увеличения latent - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentUpscaleModelLoader загружает модель, специализированную для масштабирования латентных представлений, из файла

Копировать страницуКопировать страницу

Узел LatentUpscaleModelLoader загружает модель, специализированную для масштабирования латентных представлений, из файла, хранящегося в папке `latent_upscale_models` в ComfyUI. Он автоматически определяет архитектуру модели по содержимому файла (Hunyuan Video 720p, Hunyuan Video 1080p или Latent Upsampler) и настраивает соответствующую внутреннюю модель, так что результат готов к использованию другими узлами.Он также определяет модели латентного апскейла MiniMax H3 и настраивает для них латентный апскейлер MiniMax H3.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_name`| Имя файла модели масштабирования латентных представлений для загрузки. Доступные варианты динамически формируются из файлов, присутствующих в каталоге `latent_upscale_models` в ComfyUI.| COMBO| Да| Все файлы в папке `latent_upscale_models`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Загруженная модель масштабирования латентных представлений, настроенная и готовая к использованию. В зависимости от определённого содержимого файла это может быть апскейлер Hunyuan Video 720p, апскейлер Hunyuan Video 1080p или обёрнутая модель Latent Upsampler.Модель латентного апскейла MiniMax H3 загружается как латентный апскейлер MiniMax H3.| LATENT_UPSCALE_MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentUpscaleModelLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `3de8e009e6ce777815db462117cdebf57842cdc6dd43b6760490e5d9ef8ed138`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentUpscaleModelLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentUpscaleModelLoader)

[Загрузчик checkpoint только для изображения (модель img2vid)](https://docs.comfy.org/ru/built-in-nodes/ImageOnlyCheckpointLoader)[Загрузить модель удаления фона](https://docs.comfy.org/ru/built-in-nodes/LoadBackgroundRemovalModel)
