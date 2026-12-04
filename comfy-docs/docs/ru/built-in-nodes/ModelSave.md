---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSave/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.111142+00:00
---

# Сохранить модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSave/

Merging

# Сохранить модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelSave сохраняет MODEL в хранилище вашего компьютера в виде файла контрольной точки .safetensors.

Копировать страницуКопировать страницу

Узел ModelSave сохраняет MODEL в хранилище вашего компьютера в виде файла контрольной точки `.safetensors`. Он записывает файл в выходной каталог ComfyUI, используя указанный вами префикс имени файла, и при наличии встраивает в сохранённый файл информацию о промпте рабочего процесса и метаданные модели.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, сохраняемая на диск| MODEL| Да| -  
`префикс_названия_файла`| Префикс имени файла и пути для сохраняемого файла модели (по умолчанию: “diffusion_models/ComfyUI”)| STRING| Да| -  
`prompt`| Информация о промпте рабочего процесса (предоставляется автоматически)| PROMPT| Нет| -  
`extra_pnginfo`| Дополнительные метаданные рабочего процесса (предоставляются автоматически)| EXTRA_PNGINFO| Нет| -  
  
Примечание: Сохраняемое имя файла формируется из значения `filename_prefix`, за которым следует пятизначный счётчик (например, `diffusion_models/ComfyUI_00001_.safetensors`). Если файл с таким же префиксом уже существует, счётчик увеличивается, чтобы новый файл получил уникальное имя. При наличии в сохранённый файл встраиваются промпт рабочего процесса, дополнительные метаданные и информация об архитектуре модели (например, Stable Diffusion XL, SDXL Refiner, Stable Video Diffusion или Stable Diffusion 3). Если сохранение метаданных отключено через настройки командной строки ComfyUI, промпт и дополнительные метаданные не записываются в файл.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
 _None_|  Этот узел не возвращает выходных значений| -  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSave/ru.md)

* * *

**Source fingerprint (SHA-256):** `943e60f2c596d9cbcaabe95029fd9d443df5b61c6137736a8b1b81ab78f200ea`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSave.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSave)

[Вычитание моделей](https://docs.comfy.org/ru/built-in-nodes/ModelMergeSubtract)[Сохранить веса LoRA](https://docs.comfy.org/ru/built-in-nodes/SaveLoRA)
