---
url: https://docs.comfy.org/ru/built-in-nodes/DeprecatedDiffusersLoader/
title: DeprecatedDiffusersLoader - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.613586+00:00
---

# DeprecatedDiffusersLoader - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DeprecatedDiffusersLoader/

Loaders

# DeprecatedDiffusersLoader - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел DiffusersLoader предназначен для загрузки моделей из библиотеки diffusers, в частности для загрузки моделей UNet

Копировать страницуКопировать страницу

Узел DiffusersLoader предназначен для загрузки моделей из библиотеки diffusers, в частности для загрузки моделей UNet, CLIP и VAE на основе указанных путей к моделям. Он обеспечивает интеграцию этих моделей в платформу ComfyUI, предоставляя расширенные возможности, такие как генерация изображений по текстовому описанию, манипуляция изображениями и другие.

## Входные данные

Параметр| Описание| Тип данных  
---|---|---  
`model_path`| Указывает путь к загружаемой модели. Этот путь имеет решающее значение, так как определяет, какая модель будет использоваться для последующих операций, влияя на выходные данные и возможности узла.| COMBO[STRING]  
  
## Выходные данные

Параметр| Описание| Тип данных  
---|---|---  
`model`| Загруженная модель UNet, входящая в состав выходного кортежа. Эта модель необходима для задач синтеза и манипуляции изображениями в рамках платформы ComfyUI.| MODEL  
`clip`| Загруженная модель CLIP, включаемая в выходной кортеж при запросе. Эта модель обеспечивает расширенные возможности понимания и манипуляции текстом и изображениями.| CLIP  
`vae`| Загруженная модель VAE, включаемая в выходной кортеж при запросе. Эта модель имеет решающее значение для задач, связанных с манипуляцией скрытым пространством и генерацией изображений.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DeprecatedDiffusersLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DeprecatedDiffusersLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DeprecatedDiffusersLoader)

[DeprecatedCheckpointLoader](https://docs.comfy.org/ru/built-in-nodes/DeprecatedCheckpointLoader)[SaveLoRANode](https://docs.comfy.org/ru/built-in-nodes/SaveLoRANode)
