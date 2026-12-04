---
url: https://docs.comfy.org/ru/built-in-nodes/GLIGENLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a GLIGEN - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:23.006054+00:00
---

# Загрузчик GLIGEN - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GLIGENLoader/

Loaders

# Загрузчик GLIGEN - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/gligen, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/gligen`, а также считывает модели из дополнительных путей, указанных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел `GLIGENLoader` предназначен для загрузки моделей GLIGEN, которые являются специализированными генеративными моделями. Он упрощает процесс поиска и инициализации этих моделей по указанным путям, подготавливая их к дальнейшим генеративным задачам.

## Входы

Поле| Описание| Тип Comfy  
---|---|---  
`название_gligen`| Имя загружаемой модели GLIGEN, указывающее, какой файл модели необходимо найти и загрузить. Имеет решающее значение для инициализации модели GLIGEN.| `COMBO[STRING]`  
  
## Выходы

Поле| Описание| Тип данных  
---|---|---  
`gligen`| Загруженная модель GLIGEN, готовая к использованию в генеративных задачах. Представляет собой полностью инициализированную модель, загруженную из указанного пути.| `GLIGEN`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GLIGENLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GLIGENLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GLIGENLoader)

[Загрузка модели интерполяции кадров](https://docs.comfy.org/ru/built-in-nodes/FrameInterpolationModelLoader)[Загрузчик hypernetwork](https://docs.comfy.org/ru/built-in-nodes/HypernetworkLoader)
