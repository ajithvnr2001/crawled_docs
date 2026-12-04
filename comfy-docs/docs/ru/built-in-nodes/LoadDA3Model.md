---
url: https://docs.comfy.org/ru/built-in-nodes/LoadDA3Model/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c Depth Anything 3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.339752+00:00
---

# Загрузить Depth Anything 3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadDA3Model/

Loaders

# Загрузить Depth Anything 3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел загружает модель Depth Anything 3 из файла, подготавливая её к использованию в задачах оценки глубины.

Копировать страницуКопировать страницу

Этот узел загружает модель Depth Anything 3 из файла, подготавливая её к использованию в задачах оценки глубины. Он позволяет выбрать файл модели и, при необходимости, указать числовую точность (тип данных) для весов модели.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_name`| Имя загружаемого файла модели Depth Anything 3.| STRING| Да| Список доступных файлов моделей в папке `geometry_estimation`  
`weight_dtype`| Числовая точность (тип данных) для весов модели. “default” использует исходную точность модели, “fp16” — 16-битные числа с плавающей запятой, “bf16” — bfloat16, “fp32” — 32-битные числа с плавающей запятой. (по умолчанию: “default”)| STRING| Нет| `"default"`  
`"fp16"`  
`"bf16"`  
`"fp32"`  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`DA3_MODEL`| Загруженная модель Depth Anything 3, готовая к использованию в рабочих процессах оценки глубины.| DA3_MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadDA3Model/ru.md)

* * *

**Source fingerprint (SHA-256):** `b1b3f4075cd9172bc1f274848b9300bca20d3cbd53b23d3c4a9f0986b36e409e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadDA3Model.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadDA3Model)

[Загрузить модель удаления фона](https://docs.comfy.org/ru/built-in-nodes/LoadBackgroundRemovalModel)[Загрузить LoRA (модель)](https://docs.comfy.org/ru/built-in-nodes/LoadLoraModel)
