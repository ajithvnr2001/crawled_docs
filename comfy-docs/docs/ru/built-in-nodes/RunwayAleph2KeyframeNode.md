---
url: https://docs.comfy.org/ru/built-in-nodes/RunwayAleph2KeyframeNode/
title: Runway Aleph2 \u041a\u043b\u044e\u0447\u0435\u0432\u043e\u0439 \u041a\u0430\u0434\u0440 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:57.100709+00:00
---

# Runway Aleph2 Ключевой Кадр - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RunwayAleph2KeyframeNode/

Runway

# Runway Aleph2 Ключевой Кадр - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Runway Aleph2 Keyframe привязывает изображение-ориентир к определенному моменту

Копировать страницуКопировать страницу

Узел Runway Aleph2 Keyframe привязывает изображение-ориентир к определенному моменту

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Изображение-ориентир для применения в выбранный момент входного видео.| IMAGE| Да| -  
`тайминг`| Способ размещения этого изображения на временной шкале входного видео.| COMBO| Да| См. ниже  
`ключевые кадры`| Опциональные предыдущие ключевые кадры для объединения с текущим.| KEYFRAME| Нет| -  
  
### Параметры режима Timing

Параметр `timing` имеет два режима:

Режим| Подпараметр| Описание| Диапазон  
---|---|---|---  
”Абсолютные секунды”| `seconds`| Время в секундах от начала входного видео, где применяется это изображение (по умолчанию: 0.0)| от 0.0 до 30.0, шаг 0.1  
”Доля длительности”| `fraction`| Место во входном видео, где применяется это изображение, в виде доли от его длительности (0.0 = начало, 1.0 = конец) (по умолчанию: 0.0)| от 0.0 до 1.0, шаг 0.01  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`ключевые кадры`| Цепочка ключевых кадров, включающая текущий и все ранее подключенные ключевые кадры.| KEYFRAME  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RunwayAleph2KeyframeNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b5ac6553166b7366fd35f97740861be163f91bc2353f5f83bdc2f04bf40f8478`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RunwayAleph2KeyframeNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RunwayAleph2KeyframeNode)

[Pruna P-Video-2: текст в видео](https://docs.comfy.org/ru/built-in-nodes/PrunaTextToVideoNode)[Runway Aleph2 Управляющее Изображение](https://docs.comfy.org/ru/built-in-nodes/RunwayAleph2PromptImageNode)
