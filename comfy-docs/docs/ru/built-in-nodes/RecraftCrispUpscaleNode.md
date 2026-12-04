---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftCrispUpscaleNode/
title: Recraft \u0427\u0435\u0442\u043a\u043e\u0435 \u0423\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:52.979171+00:00
---

# Recraft Четкое Увеличение Изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftCrispUpscaleNode/

Recraft

# Recraft Четкое Увеличение Изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел синхронно увеличивает разрешение изображения с помощью инструмента «crisp upscale».

Копировать страницуКопировать страницу

Этот узел синхронно увеличивает разрешение изображения с помощью инструмента «crisp upscale». Он улучшает заданное растровое изображение, повышая его разрешение, что делает изображение более чётким и чистым. Если передан пакет изображений, каждое изображение обрабатывается независимо, а результаты с увеличенным разрешением возвращаются в виде пакета.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для увеличения разрешения. Принимает пакет изображений; каждое изображение обрабатывается независимо.| IMAGE| Да| —  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Изображение с увеличенным разрешением и повышенной чёткостью. Возвращает пакет изображений, если на вход был подан пакет.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftCrispUpscaleNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `7a60c563504df7a81ce5d50e989bc4a8853f4bb30805a014c9fb567d8ec83e33`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftCrispUpscaleNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftCrispUpscaleNode)

[Recraft Creative Upscale Image](https://docs.comfy.org/ru/built-in-nodes/RecraftCreativeUpscaleNode)[Восстановление изображения Recraft](https://docs.comfy.org/ru/built-in-nodes/RecraftImageInpaintingNode)
