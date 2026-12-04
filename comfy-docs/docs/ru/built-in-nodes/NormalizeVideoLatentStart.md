---
url: https://docs.comfy.org/ru/built-in-nodes/NormalizeVideoLatentStart/
title: NormalizeVideoLatentStart - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.556957+00:00
---

# NormalizeVideoLatentStart - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/NormalizeVideoLatentStart/

Conditioning

# NormalizeVideoLatentStart - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел корректирует первые несколько кадров латентного представления видео, чтобы они больше походили на кадры, идущие после них.

Копировать страницуКопировать страницу

Этот узел корректирует первые несколько кадров латентного представления видео, чтобы они больше походили на кадры, идущие после них. Он вычисляет среднее и вариацию по набору эталонных кадров, расположенных позже в видео, и применяет те же характеристики к начальным кадрам. Это помогает уменьшить различия между начальными кадрами и остальной частью видео, создавая более плавный и согласованный переход.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`latent`| Латентное представление видео для обработки.| LATENT| Да| -  
`start_frame_count`| Количество латентных кадров для нормализации, отсчитываемое от начала (по умолчанию: 4).| INT| Да| от 1 до 16384 (макс. разрешение)  
`reference_frame_count`| Количество латентных кадров после начальных, используемых в качестве эталонных (по умолчанию: 5).| INT| Да| от 1 до 16384 (макс. разрешение)  
  
**Примечание:** Эталонные кадры берутся сразу после кадров `start_frame_count`. Если доступно меньше кадров, чем запрашивает `reference_frame_count`, узел использует столько, сколько доступно (не более чем на один меньше общего числа кадров латента). Если латент видео содержит только 1 кадр, нормализация не выполняется, и исходный латент возвращается без изменений.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`latent`| Обработанное латентное представление видео с нормализованными начальными кадрами.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/NormalizeVideoLatentStart/ru.md)

* * *

**Source fingerprint (SHA-256):** `383e5a19ee4cd8bdea5983567ddbdc30bb09c373142a1a934cea985f1b9d1b0d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/NormalizeVideoLatentStart.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/NormalizeVideoLatentStart)

[Кондиционирование изображений MiniMax H3](https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3ImageConditioning)[PiD Conditioning](https://docs.comfy.org/ru/built-in-nodes/PiDConditioning)
