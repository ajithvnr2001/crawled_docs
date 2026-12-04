---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyChromaRadianceLatentImage/
title: EmptyChromaRadianceLatentImage - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.087695+00:00
---

# EmptyChromaRadianceLatentImage - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyChromaRadianceLatentImage/

Chroma Radiance

# EmptyChromaRadianceLatentImage - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел EmptyChromaRadianceLatentImage создаёт пустое латентное изображение с указанными вами размерами для использования в рабочих процессах chroma radiance.

Копировать страницуКопировать страницу

Узел EmptyChromaRadianceLatentImage создаёт пустое латентное изображение с указанными вами размерами для использования в рабочих процессах chroma radiance. Он создаёт тензор, заполненный нулями, который служит отправной точкой для операций в латентном пространстве, позволяя вам задавать ширину, высоту и размер пакета пустого латентного изображения.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина латентного изображения в пикселях (по умолчанию: 1024)| INT| Да| 16 до MAX_RESOLUTION  
`высота`| Высота латентного изображения в пикселях (по умолчанию: 1024)| INT| Да| 16 до MAX_RESOLUTION  
`размер_пакета`| Количество латентных изображений для генерации в пакете (по умолчанию: 1)| INT| Да| 1 до 4096  
  
Примечание: `width` и `height` задаются с шагом 16, поэтому значения корректируются до кратных 16.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`samples`| Сгенерированный тензор пустого латентного изображения, заполненный нулями, с формой batch_size x 3 x height x width| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyChromaRadianceLatentImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `870cc89fb021c258c214db153cda0a32a63da1b6bf92f09cbd3b8498c363096b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyChromaRadianceLatentImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyChromaRadianceLatentImage)

[Заменить кадры видео latent](https://docs.comfy.org/ru/built-in-nodes/ReplaceVideoLatentFrames)[Пустое латентное видео Cosmos](https://docs.comfy.org/ru/built-in-nodes/EmptyCosmosLatentVideo)
