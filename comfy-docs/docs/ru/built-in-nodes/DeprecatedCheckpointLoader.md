---
url: https://docs.comfy.org/ru/built-in-nodes/DeprecatedCheckpointLoader/
title: DeprecatedCheckpointLoader - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:18.821254+00:00
---

# DeprecatedCheckpointLoader - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DeprecatedCheckpointLoader/

Loaders

# DeprecatedCheckpointLoader - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CheckpointLoader предназначен для расширенных операций загрузки, в частности для загрузки контрольных точек моделей вместе с их конфигурациями.

Копировать страницуКопировать страницу

Узел CheckpointLoader предназначен для расширенных операций загрузки, в частности для загрузки контрольных точек моделей вместе с их конфигурациями. Он обеспечивает получение компонентов модели, необходимых для инициализации и запуска генеративных моделей, включая конфигурации и контрольные точки из указанных каталогов.

## Входные данные

Параметр| Описание| Тип данных  
---|---|---  
`config_name`| Указывает имя файла конфигурации, который будет использоваться. Это критически важно для определения параметров и настроек модели, влияя на её поведение и производительность.| COMBO[STRING]  
`ckpt_name`| Указывает имя файла контрольной точки для загрузки. Это напрямую влияет на состояние инициализируемой модели, воздействуя на её начальные веса и смещения.| COMBO[STRING]  
  
## Выходные данные

Параметр| Описание| Тип данных  
---|---|---  
`model`| Представляет основную модель, загруженную из контрольной точки, готовую к дальнейшим операциям или инференсу.| MODEL  
`clip`| Предоставляет компонент модели CLIP, если он доступен и запрошен, загруженный из контрольной точки.| CLIP  
`vae`| Предоставляет компонент модели VAE, если он доступен и запрошен, загруженный из контрольной точки.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DeprecatedCheckpointLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DeprecatedCheckpointLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DeprecatedCheckpointLoader)

[Установить значение по умолчанию для объединения пар кондиционирования](https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetDefaultCombine)[DeprecatedDiffusersLoader](https://docs.comfy.org/ru/built-in-nodes/DeprecatedDiffusersLoader)
