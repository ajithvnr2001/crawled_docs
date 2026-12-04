---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPVisionLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u0432\u0438\u0434\u0435\u043d\u0438\u0435 CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:12.053388+00:00
---

# Загрузить видение CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPVisionLoader/

Loaders

# Загрузить видение CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел автоматически обнаруживает модели, расположенные в папке ComfyUI/models/clipvision, а также любые дополнительные пути к моделям

Копировать страницуКопировать страницу

Этот узел автоматически обнаруживает модели, расположенные в папке `ComfyUI/models/clip_vision`, а также любые дополнительные пути к моделям, указанные в файле `extra_model_paths.yaml`. Если вы добавили модели после запуска ComfyUI, пожалуйста, **обновите интерфейс ComfyUI** , чтобы в списке отображались последние файлы моделей.

## Входы

Поле| Описание| Тип данных  
---|---|---  
`название_clip`| Отображает все поддерживаемые файлы моделей в папке `ComfyUI/models/clip_vision`.| COMBO[STRING]  
  
## Выходы

Поле| Описание| Тип данных  
---|---|---  
`clip_vision`| Загруженная модель CLIP Vision, готовая для кодирования изображений или выполнения других задач, связанных с компьютерным зрением.| CLIP_VISION  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPVisionLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPVisionLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPVisionLoader)

[Загрузить CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPLoader)[Загрузить кондиционирование](https://docs.comfy.org/ru/built-in-nodes/ConditioningLoader)
