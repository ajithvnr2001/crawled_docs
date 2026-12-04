---
url: https://docs.comfy.org/ru/built-in-nodes/SplitAudioChannels/
title: \u0420\u0430\u0437\u0434\u0435\u043b\u0438\u0442\u044c \u0430\u0443\u0434\u0438\u043e\u043a\u0430\u043d\u0430\u043b\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:08.070995+00:00
---

# Разделить аудиоканалы - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SplitAudioChannels/

аудио

# Разделить аудиоканалы - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SplitAudioChannels разделяет стереофонический звук на отдельные левый и правый каналы.

Копировать страницуКопировать страницу

Узел SplitAudioChannels разделяет стереофонический звук на отдельные левый и правый каналы. Он принимает стереофонический аудиовход с двумя каналами и выводит два отдельных аудиопотока: один для левого канала и один для правого канала.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Стереофонический аудиовход, который необходимо разделить на каналы| AUDIO| Да| -  
  
**Примечание:** Входной аудиосигнал должен содержать ровно два канала (стерео). Узел выдаст ошибку, если входной аудиосигнал содержит только один канал.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`левый`| Разделенный аудиосигнал левого канала| AUDIO  
`правый`| Разделенный аудиосигнал правого канала| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitAudioChannels/ru.md)

* * *

**Source fingerprint (SHA-256):** `48f329f3eb9749e75eda1038c43caf42ee63d8a1fa66ab29ad3d34b5d136e323`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SplitAudioChannels.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SplitAudioChannels)

[Сохранить аудио (Opus)](https://docs.comfy.org/ru/built-in-nodes/SaveAudioOpus)[Обрезка длительности аудио](https://docs.comfy.org/ru/built-in-nodes/TrimAudioDuration)
