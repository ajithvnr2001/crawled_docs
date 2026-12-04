---
url: https://docs.comfy.org/ru/built-in-nodes/unCLIPCheckpointLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a \u043a\u043e\u043d\u0442\u0440\u043e\u043b\u044c\u043d\u043e\u0439 \u0442\u043e\u0447\u043a\u0438 unCLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:24.625099+00:00
---

# Загрузчик контрольной точки unCLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/unCLIPCheckpointLoader/

Loaders

# Загрузчик контрольной точки unCLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/checkpoints, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/checkpoints`, а также считывает модели из дополнительных путей, указанных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел unCLIPCheckpointLoader предназначен для загрузки контрольных точек (checkpoints), специально адаптированных для моделей unCLIP. Он упрощает получение и инициализацию моделей, модулей CLIP vision и VAE из указанной контрольной точки, оптимизируя процесс настройки для последующих операций или анализа.

## Входные данные

Поле| Описание| Тип Comfy  
---|---|---  
`название_ckpt`| Указывает имя загружаемой контрольной точки, определяя и извлекая нужный файл из заданного каталога, что влияет на инициализацию моделей и конфигураций.| `COMBO[STRING]`  
  
## Выходные данные

Поле| Описание| Тип Comfy| Тип Python  
---|---|---|---  
`model`| Представляет основную модель, загруженную из контрольной точки.| `MODEL`| `torch.nn.Module`  
`clip`| Представляет модуль CLIP, загруженный из контрольной точки (если доступен).| `CLIP`| `torch.nn.Module`  
`vae`| Представляет модуль VAE, загруженный из контрольной точки (если доступен).| `VAE`| `torch.nn.Module`  
`clip_vision`| Представляет модуль CLIP vision, загруженный из контрольной точки (если доступен).| `CLIP_VISION`| `torch.nn.Module`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/unCLIPCheckpointLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/unCLIPCheckpointLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/unCLIPCheckpointLoader)

[Тройной загрузчик CLIP](https://docs.comfy.org/ru/built-in-nodes/TripleCLIPLoader)[Загрузить модель диффузии](https://docs.comfy.org/ru/built-in-nodes/UNETLoader)
