---
url: https://docs.comfy.org/ru/built-in-nodes/UNETLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c \u0434\u0438\u0444\u0444\u0443\u0437\u0438\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:16.710002+00:00
---

# Загрузить модель диффузии - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/UNETLoader/

Loaders

# Загрузить модель диффузии - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел UNETLoader предназначен для загрузки U-Net моделей по имени, упрощая использование предварительно обученных архитектур U-Net в системе.

Копировать страницуКопировать страницу

Узел `UNETLoader` предназначен для загрузки U-Net моделей по имени, упрощая использование предварительно обученных архитектур U-Net в системе. Этот узел обнаружит модели, расположенные в папке `ComfyUI/models/diffusion_models`.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`название_unet`| Указывает имя загружаемой U-Net модели. Это имя используется для поиска модели в заданной структуре каталогов, что позволяет динамически загружать различные U-Net модели.| COMBO[STRING]  
`тип_данных_веса`| 🚧 fp8_e4m3fn fp9_e5m2| …  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`model`| Возвращает загруженную U-Net модель, позволяя использовать её для дальнейшей обработки или логического вывода в системе.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/UNETLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/UNETLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/UNETLoader)

[Загрузчик контрольной точки unCLIP](https://docs.comfy.org/ru/built-in-nodes/unCLIPCheckpointLoader)[Загрузить модель апскейла](https://docs.comfy.org/ru/built-in-nodes/UpscaleModelLoader)
