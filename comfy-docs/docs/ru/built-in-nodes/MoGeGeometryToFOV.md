---
url: https://docs.comfy.org/ru/built-in-nodes/MoGeGeometryToFOV/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c FoV \u0438\u0437 \u0433\u0435\u043e\u043c\u0435\u0442\u0440\u0438\u0438 MoGe - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:43.692326+00:00
---

# Получить FoV из геометрии MoGe - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MoGeGeometryToFOV/

Geometry Estimation

# Получить FoV из геометрии MoGe - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел вычисляет угол обзора и фокусное расстояние на основе внутренних параметров камеры, хранящихся в объекте геометрии MoGe.

Копировать страницуКопировать страницу

Этот узел вычисляет угол обзора и фокусное расстояние на основе внутренних параметров камеры, хранящихся в объекте геометрии MoGe. Он может возвращать вертикальный, горизонтальный или диагональный FOV в градусах или радианах. Выход вертикального FOV можно использовать, например, для подачи на вход узла SAM3DBody_Predict.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`moge_geometry`| Объект геометрии MoGe. Он должен содержать матрицу внутренних параметров и хотя бы один из типов данных `image`, `points` или `depth`, которые используются для чтения высоты в пикселях при преобразовании фокусного расстояния.| MOGE_GEOMETRY| Да| —  
`ось`| Ось, вдоль которой вычисляется FOV: “vertical” (fov_y), “horizontal” (fov_x) или “diagonal” (по умолчанию: “vertical”).| COMBO| Да| ”vertical"  
"horizontal"  
"diagonal”  
`единица измерения`| Единица вывода для FOV (по умолчанию: “degrees”).| COMBO| Да| ”degrees"  
"radians”  
  
Примечание: Узел выдаёт ошибку, если `moge_geometry` не содержит внутренних параметров (у панорамной геометрии их нет) или если он не содержит ни данных `image`, ни `points`, ни `depth`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`fov`| Угол обзора вдоль выбранной оси в выбранных единицах измерения (градусах или радианах).| FLOAT  
`focal_pixels`| Фокусное расстояние объектива в пикселях, вычисленное на основе вертикального внутреннего параметра и высоты в пикселях.| FLOAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MoGeGeometryToFOV/ru.md)

* * *

**Source fingerprint (SHA-256):** `983dc984847f93a8e002c73982571ecb38b7bae9c3dc4c201d9be17f785dcaed`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MoGeGeometryToFOV.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MoGeGeometryToFOV)

[Постобработка Marigold V2](https://docs.comfy.org/ru/built-in-nodes/MarigoldV2PostProcess)[MoGe инференс](https://docs.comfy.org/ru/built-in-nodes/MoGeInference)
