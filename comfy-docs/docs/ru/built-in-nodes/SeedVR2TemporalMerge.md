---
url: https://docs.comfy.org/ru/built-in-nodes/SeedVR2TemporalMerge/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c SeedVR2 latents - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:05.236369+00:00
---

# Объединить SeedVR2 latents - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SeedVR2TemporalMerge/

Seedvr

# Объединить SeedVR2 latents - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел объединяет семплированные временные чанки скрытого представления SeedVR2 в одно полное скрытое представление полной длины.

Копировать страницуКопировать страницу

Этот узел объединяет семплированные временные чанки скрытого представления SeedVR2 в одно полное скрытое представление полной длины. Когда указано временное перекрытие, он применяет кроссфейд с окном Ханна к каждой перекрывающейся области для создания плавных переходов между чанками; когда перекрытие равно 0, выполняется простое объединение.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`latents`| Семплированные временные чанки в порядке следования.| LATENT| Да| Список скрытых представлений  
`temporal_overlap`| Значение temporal_overlap из выхода узла Split SeedVR2 Latent. 0 = простое объединение. (по умолчанию: 0)| INT| Да| от 0 до 16384  
  
**Примечание:** Значение `temporal_overlap` должно быть больше или равно 0. Все чанки должны быть 5-мерными видеолатентами (B, C, T, H, W) и совпадать по всем размерностям, кроме временной оси (T); только последний чанк может быть короче остальных. Если передан только один чанк, он возвращается без изменений.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`latent`| Объединенное скрытое представление полной длины.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeedVR2TemporalMerge/ru.md)

* * *

**Source fingerprint (SHA-256):** `647653fc651462f62bcc9dca2919cfcaa4b476b4c679b0a1111698facab83f28`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SeedVR2TemporalMerge.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SeedVR2TemporalMerge)

[Разделить SeedVR2 latent](https://docs.comfy.org/ru/built-in-nodes/SeedVR2TemporalChunk)[Пустое латентное изображение Stable Cascade](https://docs.comfy.org/ru/built-in-nodes/StableCascade_EmptyLatentImage)
