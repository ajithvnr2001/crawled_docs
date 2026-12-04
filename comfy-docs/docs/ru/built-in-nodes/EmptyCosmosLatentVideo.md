---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyCosmosLatentVideo/
title: \u041f\u0443\u0441\u0442\u043e\u0435 \u043b\u0430\u0442\u0435\u043d\u0442\u043d\u043e\u0435 \u0432\u0438\u0434\u0435\u043e Cosmos - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.576032+00:00
---

# Пустое латентное видео Cosmos - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyCosmosLatentVideo/

Cosmos

# Пустое латентное видео Cosmos - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

EmptyCosmosLatentVideo создает пустой латентный видеотензор с заданными размерами.

Копировать страницуКопировать страницу

EmptyCosmosLatentVideo создает пустой латентный видеотензор с заданными размерами. Он генерирует заполненное нулями латентное представление, которое может использоваться в качестве отправной точки для рабочих процессов генерации видео, с настраиваемыми параметрами ширины, высоты, длины и размера пакета.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина латентного видео в пикселях (по умолчанию: 1280, шаг 16)| INT| Да| от 16 до MAX_RESOLUTION  
`высота`| Высота латентного видео в пикселях (по умолчанию: 704, шаг 16)| INT| Да| от 16 до MAX_RESOLUTION  
`длина`| Количество кадров в латентном видео (по умолчанию: 121, шаг 8)| INT| Да| от 1 до MAX_RESOLUTION  
`размер_пакета`| Количество латентных видео для генерации в одном пакете (по умолчанию: 1)| INT| Нет| 1 до 4096  
  
Примечание: Латентный тензор пространственно уменьшен в 8 раз по высоте и ширине и содержит 16 каналов. Количество временных кадров латентного представления вычисляется по формуле `((length - 1) // 8) + 1`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`samples`| Сгенерированный пустой латентный видеотензор с нулевыми значениями| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyCosmosLatentVideo/ru.md)

* * *

**Source fingerprint (SHA-256):** `7ee194324b02367ed853f6d36bc51742081bac6a9469c4a619586e0560a1b33b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyCosmosLatentVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyCosmosLatentVideo)

[EmptyChromaRadianceLatentImage](https://docs.comfy.org/ru/built-in-nodes/EmptyChromaRadianceLatentImage)[Пустой Flux 2 latent](https://docs.comfy.org/ru/built-in-nodes/EmptyFlux2LatentImage)
