---
url: https://docs.comfy.org/ru/built-in-nodes/MediaPipeFaceMeshVisualize/
title: MediaPipe Face Mesh \u0412\u0438\u0437\u0443\u0430\u043b\u0438\u0437\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:40.443812+00:00
---

# MediaPipe Face Mesh Визуализация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MediaPipeFaceMeshVisualize/

Detection

# MediaPipe Face Mesh Визуализация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Рисует точки лицевых ориентиров и соединительные линии (лицевую сетку) поверх входного изображения.

Копировать страницуКопировать страницу

## Обзор

Рисует точки лицевых ориентиров и соединительные линии (лицевую сетку) поверх входного изображения. Этот узел использует данные ориентиров, полученные от узла обнаружения лиц, для визуализации обнаруженных черт лица, таких как глаза, нос, рот и контур лица.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`face_landmarks`| Данные лицевых ориентиров от узла обнаружения.| FACE_LANDMARKS| Да|   
`image`| Изображение, на котором будет нарисована сетка. Если не подключено, будет использован черный холст того же размера, что и результат обнаружения.| IMAGE| Нет|   
`connections`| Определяет, какие части лицевой сетки рисовать. `"all"` рисует полную сетку (овал, глаза, брови, губы, радужки, нос). `"fill"` рисует сплошной многоугольник овала лица (маска силуэта). `"custom"` позволяет включать/отключать каждую черту индивидуально. (по умолчанию: `"all"`)| COMBO| Да| `"all"`  
`"fill"`  
`"custom"`  
`color`| Цвет линий и точек сетки. (по умолчанию: `#00ff00`)| COLOR| Да|   
`thickness`| Толщина линий сетки в пикселях. Значение 0 отключает рисование линий. (по умолчанию: 1)| INT| Да| от 0 до 8  
`point_size`| Радиус точек ориентиров в пикселях. Значение 0 отключает рисование точек. (по умолчанию: 2)| INT| Да| от 0 до 16  
  
**Примечание к параметру`connections`:** При выборе значения `"custom"` появляются дополнительные логические входы для каждой черты лица (например, `face_oval`, `lips`, `left_eye`, `right_eye`, `left_eyebrow`, `right_eyebrow`, `left_iris`, `right_iris`, `nose`, `tesselation`). Будут нарисованы только включенные черты.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Входное изображение с нарисованной на нем сеткой лицевых ориентиров.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MediaPipeFaceMeshVisualize/ru.md)

* * *

**Source fingerprint (SHA-256):** `fb5437d73378b0c8daa68669c2e19058ccb7133ed68fc51c8d4c5bab8662f243`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MediaPipeFaceMeshVisualize.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MediaPipeFaceMeshVisualize)

[MediaPipe Face Mask](https://docs.comfy.org/ru/built-in-nodes/MediaPipeFaceMask)[RT-DETR Обнаружение](https://docs.comfy.org/ru/built-in-nodes/RTDETR_detect)
