---
url: https://docs.comfy.org/ru/built-in-nodes/UpscaleModelLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c \u0430\u043f\u0441\u043a\u0435\u0439\u043b\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:17.271016+00:00
---

# Загрузить модель апскейла - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/UpscaleModelLoader/

Loaders

# Загрузить модель апскейла - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/upscalemodels, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/upscale_models`, а также считывает модели из дополнительных путей, настроенных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел UpscaleModelLoader предназначен для загрузки моделей повышения разрешения из указанной директории. Он обеспечивает извлечение и подготовку моделей повышения разрешения для задач увеличения изображений, гарантируя, что модели правильно загружены и настроены для выполнения.

## Входы

Поле| Описание| Тип Comfy  
---|---|---  
`название_модели`| Указывает имя загружаемой модели повышения разрешения, идентифицируя и извлекая правильный файл модели из директории моделей повышения разрешения.| `COMBO[STRING]`  
  
## Выходы

Поле| Описание| Тип Comfy  
---|---|---  
`upscale_model`| Возвращает загруженную и подготовленную модель повышения разрешения, готовую к использованию в задачах увеличения изображений.| `UPSCALE_MODEL`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/UpscaleModelLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/UpscaleModelLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/UpscaleModelLoader)

[Загрузить модель диффузии](https://docs.comfy.org/ru/built-in-nodes/UNETLoader)[Загрузить VAE](https://docs.comfy.org/ru/built-in-nodes/VAELoader)
