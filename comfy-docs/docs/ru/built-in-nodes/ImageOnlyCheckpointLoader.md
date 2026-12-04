---
url: https://docs.comfy.org/ru/built-in-nodes/ImageOnlyCheckpointLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a checkpoint \u0442\u043e\u043b\u044c\u043a\u043e \u0434\u043b\u044f \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f (\u043c\u043e\u0434\u0435\u043b\u044c img2vid) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.078218+00:00
---

# Загрузчик checkpoint только для изображения (модель img2vid) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageOnlyCheckpointLoader/

Loaders

# Загрузчик checkpoint только для изображения (модель img2vid) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/checkpoints, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/checkpoints`, а также считывает модели из дополнительных путей, указанных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Данный узел специализируется на загрузке контрольных точек (checkpoints) специально для моделей, работающих с изображениями, в рамках рабочих процессов генерации видео. Он эффективно извлекает и настраивает необходимые компоненты из заданной контрольной точки, фокусируясь на аспектах модели, связанных с изображениями.

## Входные данные

Поле| Описание| Тип данных  
---|---|---  
`название_ckpt`| Указывает имя загружаемой контрольной точки. Критически важно для идентификации и извлечения правильного файла контрольной точки из предопределенного списка.| COMBO[STRING]  
  
## Выходные данные

Поле| Описание| Тип данных  
---|---|---  
`model`| Возвращает основную модель, загруженную из контрольной точки, настроенную для обработки изображений в контексте генерации видео.| MODEL  
`clip_vision`| Предоставляет компонент CLIP vision из контрольной точки, адаптированный для понимания изображений и извлечения признаков.| `CLIP_VISION`  
`vae`| Передает компонент вариационного автоэнкодера (VAE), необходимый для задач манипуляции и генерации изображений.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageOnlyCheckpointLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageOnlyCheckpointLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageOnlyCheckpointLoader)

[Загрузчик hypernetwork](https://docs.comfy.org/ru/built-in-nodes/HypernetworkLoader)[Загрузить модель увеличения latent](https://docs.comfy.org/ru/built-in-nodes/LatentUpscaleModelLoader)
