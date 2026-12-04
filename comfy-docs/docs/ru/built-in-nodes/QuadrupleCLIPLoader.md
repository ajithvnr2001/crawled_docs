---
url: https://docs.comfy.org/ru/built-in-nodes/QuadrupleCLIPLoader/
title: QuadrupleCLIPLoader - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:50.758173+00:00
---

# QuadrupleCLIPLoader - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/QuadrupleCLIPLoader/

Loaders

# QuadrupleCLIPLoader - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Quadruple CLIP Loader (Четверной загрузчик CLIP)

Копировать страницуКопировать страницу

**Quadruple CLIP Loader (Четверной загрузчик CLIP)** QuadrupleCLIPLoader — один из основных узлов ComfyUI, впервые добавленный для поддержки модели HiDream I1 версии. Если этот узел отсутствует, попробуйте обновить ComfyUI до последней версии, чтобы обеспечить его поддержку. Для работы требуется 4 модели CLIP, соответствующие параметрам `clip_name1`, `clip_name2`, `clip_name3` и `clip_name4`, и на выходе он предоставляет модель CLIP для последующих узлов. Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/text_encoders`, а также считывает модели из дополнительных путей, настроенных в файле extra_model_paths.yaml. Иногда после добавления моделей может потребоваться **перезагрузить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей в соответствующей папке.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QuadrupleCLIPLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/QuadrupleCLIPLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/QuadrupleCLIPLoader)

[Загрузчик PhotoMaker](https://docs.comfy.org/ru/built-in-nodes/PhotoMakerLoader)[Загрузить модель стиля](https://docs.comfy.org/ru/built-in-nodes/StyleModelLoader)
