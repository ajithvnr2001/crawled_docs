---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyYuE2LatentAudio/
title: \u041f\u0443\u0441\u0442\u043e\u0435 \u043b\u0430\u0442\u0435\u043d\u0442\u043d\u043e\u0435 \u0430\u0443\u0434\u0438\u043e YuE2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.130654+00:00
---

# Пустое латентное аудио YuE2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyYuE2LatentAudio/

Yue2

# Пустое латентное аудио YuE2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт пустой аудиолатент для YuE2 с размером, соответствующим выбранной длительности и размеру пакета.

Копировать страницуКопировать страницу

Этот узел создаёт пустой аудиолатент для YuE2 с размером, соответствующим выбранной длительности и размеру пакета. Он создаёт беззвучные данные-заполнители для аудио, которые последующие узлы могут заполнить во время генерации аудио.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`seconds`| Длина создаваемого аудиолатента в секундах (по умолчанию: 120.0). Количество латентных кадров вычисляется из этого значения, минимум — 1 кадр.| FLOAT| Да| от 0.04 до 1000.0 (шаг 0.04)  
`batch_size`| Количество аудиолатентов, создаваемых в одном пакете (по умолчанию: 1).| INT| Да| от 1 до 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Пустой аудиолатент, содержащий тензор нулей, размер которого задаётся `batch_size` и количеством кадров, вычисленным из `seconds`. Помечен как аудиотип с коэффициентом временного уменьшения масштаба 1920.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyYuE2LatentAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `3397e3feb534c87d9790bbfe36e8e641476d9b6aa00d75a4e6d0c32f4a948563`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyYuE2LatentAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyYuE2LatentAudio)

[VOIDWarpedNoiseSource](https://docs.comfy.org/ru/built-in-nodes/VOIDWarpedNoiseSource)[Пустой LatentAudio](https://docs.comfy.org/ru/built-in-nodes/EmptyLatentAudio)
