---
url: https://docs.comfy.org/ru/built-in-nodes/CheckpointSave/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u0441heckpoint - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:12.556278+00:00
---

# Сохранить сheckpoint - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CheckpointSave/

Merging

# Сохранить сheckpoint - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Save Checkpoint предназначен для сохранения полной модели Stable Diffusion (включая компоненты UNet

Копировать страницуКопировать страницу

Узел `Save Checkpoint` предназначен для сохранения полной модели Stable Diffusion (включая компоненты UNet, CLIP и VAE) в виде файла контрольной точки в формате **.safetensors**. Узел Save Checkpoint в основном используется в процессах слияния моделей. После создания новой объединенной модели с помощью таких узлов, как `ModelMergeSimple`, `ModelMergeBlocks` и других, вы можете использовать этот узел для сохранения результата в виде файла контрольной точки, пригодного для повторного использования.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`модель`| Параметр model представляет основную модель, состояние которой необходимо сохранить. Он необходим для фиксации текущего состояния модели с целью последующего восстановления или анализа.| MODEL  
`clip`| Параметр clip предназначен для модели CLIP, связанной с основной моделью, что позволяет сохранить её состояние вместе с основной моделью.| CLIP  
`vae`| Параметр vae предназначен для вариационного автоэнкодера (VAE), что позволяет сохранить его состояние для последующего использования или анализа вместе с основной моделью и CLIP.| VAE  
`префикс_названия_файла`| Этот параметр задает префикс для имени файла, под которым будет сохранена контрольная точка.| STRING  
  
Кроме того, узел имеет два скрытых входных параметра для метаданных: **prompt (PROMPT)** : Информация о рабочем процессе (промпт) **extra_pnginfo (EXTRA_PNGINFO)** : Дополнительная информация PNG

## Выходные данные

Этот узел выводит файл контрольной точки, соответствующий путь к выходному файлу — директория `output/checkpoints/`

## Совместимость с архитектурами

  * **Полная поддержка в настоящее время** : SDXL, SD3, SVD и другие основные архитектуры, см. [исходный код](https://github.com/comfyanonymous/ComfyUI/blob/master/comfy_extras/nodes_model_merging.py#L176-L189)
  * **Базовая поддержка** : Другие архитектуры могут быть сохранены, но без стандартизированной информации метаданных



## Связанные ссылки

Исходный код: [nodes_model_merging.py#L227](https://github.com/comfyanonymous/ComfyUI/blob/master/comfy_extras/nodes_model_merging.py#L227)

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CheckpointSave/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CheckpointSave.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CheckpointSave)

[ModelMergeWAN2_1](https://docs.comfy.org/ru/built-in-nodes/ModelMergeWAN2_1)[Сложение CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPMergeAdd)
