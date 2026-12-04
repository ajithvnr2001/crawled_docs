---
url: https://docs.comfy.org/ru/built-in-nodes/StyleModelLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c \u0441\u0442\u0438\u043b\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.301625+00:00
---

# Загрузить модель стиля - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StyleModelLoader/

Loaders

# Загрузить модель стиля - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/stylemodels, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/style_models`, а также считывает модели из дополнительных путей, указанных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел StyleModelLoader предназначен для загрузки модели стиля из указанного пути. Его основная задача — поиск и инициализация моделей стилей, которые можно использовать для применения определённых художественных стилей к изображениям, что позволяет настраивать визуальные результаты на основе загруженной модели стиля.

## Входные параметры

Имя параметра| Описание| Comfy dtype| Python dtype  
---|---|---|---  
`название_модели_стиля`| Указывает имя загружаемой модели стиля. Это имя используется для поиска файла модели в заданной структуре каталогов, что позволяет динамически загружать различные модели стилей в зависимости от ввода пользователя или потребностей приложения.| COMBO[STRING]| `str`  
  
## Выходные параметры

Имя параметра| Описание| Comfy dtype| Python dtype  
---|---|---|---  
`style_model`| Возвращает загруженную модель стиля, готовую к применению стилей к изображениям. Это обеспечивает динамическую настройку визуальных результатов путём применения различных художественных стилей.| `STYLE_MODEL`| `StyleModel`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StyleModelLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StyleModelLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StyleModelLoader)

[QuadrupleCLIPLoader](https://docs.comfy.org/ru/built-in-nodes/QuadrupleCLIPLoader)[Тройной загрузчик CLIP](https://docs.comfy.org/ru/built-in-nodes/TripleCLIPLoader)
