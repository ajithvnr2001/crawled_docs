---
url: https://docs.comfy.org/ru/built-in-nodes/ImageOnlyCheckpointSave/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u0442\u043e\u043b\u044c\u043a\u043e checkpoint \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.180214+00:00
---

# Сохранить только checkpoint изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageOnlyCheckpointSave/

Merging

# Сохранить только checkpoint изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел сохраняет файл чекпоинта, который объединяет модель вместе с её энкодером CLIP vision и VAE.

Копировать страницуКопировать страницу

Этот узел сохраняет файл чекпоинта, который объединяет модель вместе с её энкодером CLIP vision и VAE. Файл записывается в формате safetensors в выходной каталог с использованием заданного префикса имени файла, что позволяет сохранить связанные с изображениями компоненты модели в виде одного чекпоинта.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, сохраняемая в чекпоинте| MODEL| Да| -  
`clip_vision`| Энкодер CLIP vision, сохраняемый в чекпоинте| CLIP_VISION| Да| -  
`vae`| VAE (вариационный автоэнкодер), сохраняемый в чекпоинте| VAE| Да| -  
`префикс_названия_файла`| Префикс имени выходного файла (по умолчанию: “checkpoints/ComfyUI”)| STRING| Да| -  
`prompt`| Скрытый параметр, который получает данные промпта рабочего процесса| PROMPT| Нет| -  
`extra_pnginfo`| Скрытый параметр, который получает дополнительные метаданные PNG| EXTRA_PNGINFO| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
-| Этот узел не возвращает выходные данные| -  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageOnlyCheckpointSave/ru.md)

* * *

**Source fingerprint (SHA-256):** `8ff4b3a78d8da523eaa5f784f847e954ba73b4d6037e748dcce592b447fcdee9`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageOnlyCheckpointSave.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageOnlyCheckpointSave)

[Сохранить CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPSave)[Слияние моделей](https://docs.comfy.org/ru/built-in-nodes/ModelMergeAdd)
