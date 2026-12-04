---
url: https://docs.comfy.org/ru/built-in-nodes/LatentOperationBlend/
title: \u0421\u043c\u0435\u0448\u0438\u0432\u0430\u043d\u0438\u0435 \u043e\u043f\u0435\u0440\u0430\u0446\u0438\u0439 \u0441 \u043b\u0430\u0442\u0435\u043d\u0442\u043e\u043c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.198596+00:00
---

# Смешивание операций с латентом - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentOperationBlend/

Operations

# Смешивание операций с латентом - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт латентную операцию, которая смешивает латент с эталонным латентом и возвращает эту операцию, чтобы её можно было подключить к таким узлам

Копировать страницуКопировать страницу

Этот узел создаёт латентную операцию, которая смешивает латент с эталонным латентом и возвращает эту операцию, чтобы её можно было подключить к таким узлам, как Latent Apply Operation или Latent Apply Operation CFG. Если эталон имеет другой пространственный размер, он масштабируется до целевого латента с помощью интерполяции ближайшего соседа, а эталон с меньшим размером пакета повторяется, чтобы соответствовать целевому размеру пакета. Значение `strength`, равное 0, оставляет латент без изменений. Этот узел помечен как экспериментальный.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`эталон`| Латент, с которым выполняется смешивание. Его сэмплы приводятся к устройству и типу данных обрабатываемого латента, затем масштабируются и повторяются, чтобы соответствовать ему.| LATENT| Да| -  
`сила`| Насколько сильно смешивать с эталоном: 0 оставляет латент без изменений, 1 соответствует масштабированному эталонному латенту (по умолчанию: 1.0).| FLOAT| Да| 0.0–1.0 (шаг 0.0001)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`operation`| Операция смешивания, которую можно применить к сэмплам латента.| LATENT_OPERATION  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentOperationBlend/ru.md)

* * *

**Source fingerprint (SHA-256):** `5890089afddf83ddd4edd992606509b118aac9ef13eb89589f73fa75e0b9dd5a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentOperationBlend.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentOperationBlend)

[Применить операцию к латенту CFG](https://docs.comfy.org/ru/built-in-nodes/LatentApplyOperationCFG)[Операция латента: резкость](https://docs.comfy.org/ru/built-in-nodes/LatentOperationSharpen)
