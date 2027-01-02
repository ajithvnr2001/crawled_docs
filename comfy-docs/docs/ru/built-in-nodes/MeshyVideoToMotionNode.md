---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyVideoToMotionNode/
title: Meshy: \u0412\u0438\u0434\u0435\u043e \u0432 \u0434\u0432\u0438\u0436\u0435\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:21.518957+00:00
---

# Meshy: Видео в движение - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyVideoToMotionNode/

Meshy

# Meshy: Видео в движение - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Meshy: Video to Motion преобразует видео с одним человеком в клип движения

Копировать страницуКопировать страницу

Узел Meshy: Video to Motion преобразует видео с одним человеком в клип движения, который узел Meshy: Animate Model может применить к 3D-персонажу с использованием API Meshy.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видео с одним человеком, которое нужно преобразовать в клип движения. Снимите одного человека так, чтобы всё тело было в кадре.| VIDEO| Да| от 2 до 60 секунд  
  
**Примечание:** Видео должно длиться от 2 до 60 секунд и иметь размер от 300 до 4096 пикселей по каждой стороне; иначе узел выдаст ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`motion_task_id`| Идентификатор задачи сгенерированного клипа движения для узла Meshy: Animate Model.| MESHY_MOTION_TASK_ID, STRING  
`GLB`| Клип движения в виде файла GLB.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyVideoToMotionNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `a4a464aec6f834e4b06eb21a5d266f09b5b46264d54efcf6ae417607da54802f`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyVideoToMotionNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyVideoToMotionNode)

[Meshy: Модель текстуры](https://docs.comfy.org/ru/built-in-nodes/MeshyTextureNode)[Rodin 3D Generate - Детальная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Detail)
