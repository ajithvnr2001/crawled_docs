---
url: https://docs.comfy.org/ru/built-in-nodes/SelectVAEDevice/
title: \u0412\u044b\u0431\u043e\u0440 \u0443\u0441\u0442\u0440\u043e\u0439\u0441\u0442\u0432\u0430 \u0434\u043b\u044f VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:05.570354+00:00
---

# Выбор устройства для VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SelectVAEDevice/

Multigpu

# Выбор устройства для VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел позволяет вручную выбрать, на каком GPU-устройстве должна размещаться модель VAE.

Копировать страницуКопировать страницу

## Обзор

Этот узел позволяет вручную выбрать, на каком GPU-устройстве должна размещаться модель VAE. По умолчанию VAE размещается на устройстве, назначенном загрузчиком моделей, но вы можете закрепить его за конкретным GPU (например, `gpu:0`, `gpu:1`). Если выбранное устройство недоступно на вашей машине, узел передает VAE без изменений и выводит сообщение в лог, а не завершается ошибкой.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`vae`| Модель VAE для назначения на конкретное устройство.| VAE| Да|   
`устройство`| Целевое устройство для VAE. `"default"` восстанавливает устройство, назначенное загрузчиком. `"gpu:N"` закрепляет VAE за N-м доступным GPU. CPU не поддерживается и будет проигнорирован при выборе. (по умолчанию: `"default"`)| COMBO| Да| `"default"`  
`"gpu:0"`  
`"gpu:1"`  
`"gpu:2"`  
`"gpu:3"`  
`"gpu:4"`  
`"gpu:5"`  
`"gpu:6"`  
`"gpu:7"`  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`vae`| Модель VAE, теперь назначенная на выбранное устройство. Если запрошенное устройство недоступно или недействительно, VAE передается без изменений.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SelectVAEDevice/ru.md)

* * *

**Source fingerprint (SHA-256):** `011154043fc02f930b0074de656bb24baf4dfe74bcfd2e89ea76284f0a5b7d8e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SelectVAEDevice.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SelectVAEDevice)

[Выбор устройства для модели](https://docs.comfy.org/ru/built-in-nodes/SelectModelDevice)[Comfy Cloud Flux 2 Текст в изображение [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudFlux2TextToImageNode)
