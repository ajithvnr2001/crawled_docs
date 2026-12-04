---
url: https://docs.comfy.org/ru/built-in-nodes/RunwayAleph2VideoToVideoNode/
title: Runway Aleph2 \u0412\u0438\u0434\u0435\u043e \u0432 \u0412\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:57.445203+00:00
---

# Runway Aleph2 Видео в Видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RunwayAleph2VideoToVideoNode/

Runway

# Runway Aleph2 Видео в Видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел редактирует видео с помощью текстовой подсказки, используя модель Aleph2 от Runway.

Копировать страницуКопировать страницу

## Обзор

Этот узел редактирует видео с помощью текстовой подсказки, используя модель Aleph2 от Runway. Он преобразует ваш видеоматериал путем изменения стиля, освещения, добавления или удаления элементов, либо изменения ракурса, сохраняя при этом исходное движение и тайминг.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Описывает, что должно появиться на выходе (1-1000 символов).| STRING| Да| 1-1000 символов  
`video`| Входное видео для редактирования. Должно быть длительностью 2-30 секунд с частотой кадров 30 к/с или ниже.| VIDEO| Да| Длительность 2-30 секунд, макс. 30 к/с  
`seed`| Случайное зерно для генерации (по умолчанию: 0).| INT| Да| от 0 до 4294967295  
`public_figure_threshold`| Модерация контента для узнаваемых публичных личностей (по умолчанию: “low”).| COMBO| Да| ”auto"  
"low”  
`keyframes`| Направляющие изображения, привязанные к входному видео, из узлов Aleph2 Keyframe (до 5). Используйте либо ключевые кадры, либо направляющие изображения, но не одновременно.| KEYFRAME| Нет| До 5 элементов  
`prompt_images`| Направляющие изображения, привязанные к выходному видео, из узлов Aleph2 Prompt Image (до 5). Используйте либо ключевые кадры, либо направляющие изображения, но не одновременно.| PROMPT_IMAGE| Нет| До 5 элементов  
  
**Важные ограничения:**

  * Входное видео должно быть длительностью от 2 до 30 секунд и иметь частоту кадров 30 к/с или ниже.
  * Для направления можно использовать либо `keyframes`, либо `prompt_images`, но не одновременно.
  * Каждый направляющий вход (ключевые кадры или направляющие изображения) поддерживает максимум 5 элементов.
  * Временные метки ключевых кадров и направляющих изображений не должны превышать длительность входного видео.



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Отредактированное видео, сгенерированное моделью Aleph2.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RunwayAleph2VideoToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `bda4d0f49843c1a8f311ddbce5911a2a157cae798a26f7a183b31fe41686d0b7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RunwayAleph2VideoToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RunwayAleph2VideoToVideoNode)

[Runway Aleph2 Управляющее Изображение](https://docs.comfy.org/ru/built-in-nodes/RunwayAleph2PromptImageNode)[Runway: Первый-Последний кадр в видео](https://docs.comfy.org/ru/built-in-nodes/RunwayFirstLastFrameNode)
