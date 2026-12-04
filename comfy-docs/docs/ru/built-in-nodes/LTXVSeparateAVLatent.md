---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVSeparateAVLatent/
title: \u0420\u0430\u0437\u0434\u0435\u043b\u0438\u0442\u044c AV-\u043b\u0430\u0442\u0435\u043d\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:34.090338+00:00
---

# Разделить AV-латент - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVSeparateAVLatent/

Ltxv

# Разделить AV-латент - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXVSeparateAVLatent разделяет объединённый аудиовизуальный латент на два отдельных латента: один содержит видеоданные, а другой — аудиоданные.

Копировать страницуКопировать страницу

Узел LTXVSeparateAVLatent разделяет объединённый аудиовизуальный латент на два отдельных латента: один содержит видеоданные, а другой — аудиоданные. Это работает с любой аудиовизуальной моделью, например LTXV или MiniMax H3. Тензор `samples` разделяется по первому измерению: первый элемент становится видеолатентом, а второй — аудиолатентом; если присутствует маска шума `noise_mask`, она разделяется таким же образом.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`av_latent`| Объединённое аудиовизуальное латентное представление, которое нужно разделить на видеолатент и аудиолатент.| LATENT| Да| N/A  
  
**Примечание:** Тензор `samples` входного латента должен содержать не менее двух элементов по первому измерению (размер пакета). Первый элемент используется для видеолатента, второй — для аудиолатента. Если присутствует `noise_mask`, она разделяется аналогичным образом.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video_latent`| Латентное представление, содержащее разделённые видеоданные.| LATENT  
`audio_latent`| Латентное представление, содержащее разделённые аудиоданные.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVSeparateAVLatent/ru.md)

* * *

**Source fingerprint (SHA-256):** `22ed38bbc1b5716cee380c35c50455810f79c273f51bbe6a535c9ae33192afe6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVSeparateAVLatent.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVSeparateAVLatent)

[LTXVLatentUpsampler](https://docs.comfy.org/ru/built-in-nodes/LTXVLatentUpsampler)[Пустой MiniMax H3 AV латент](https://docs.comfy.org/ru/built-in-nodes/EmptyMiniMaxH3LatentAV)
