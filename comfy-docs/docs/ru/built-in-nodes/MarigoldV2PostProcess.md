---
url: https://docs.comfy.org/ru/built-in-nodes/MarigoldV2PostProcess/
title: \u041f\u043e\u0441\u0442\u043e\u0431\u0440\u0430\u0431\u043e\u0442\u043a\u0430 Marigold V2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:39.962304+00:00
---

# Постобработка Marigold V2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MarigoldV2PostProcess/

Geometry Estimation

# Постобработка Marigold V2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел преобразует декодированное предсказание Marigold V2 в изображение для просмотра.

Копировать страницуКопировать страницу

Этот узел преобразует декодированное предсказание Marigold V2 в изображение для просмотра. Он принимает необработанный тензор предсказания и форматирует его в зависимости от типа предсказания: нормализованная глубина (близкие объекты выглядят яркими), поверхностные нормали единичной длины или альбедо sRGB.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Декодированное предсказание Marigold V2, которое нужно преобразовать в отображаемое изображение.| IMAGE| Да| -  
`prediction`| Тип предсказания, содержащегося во входных данных, который определяет способ преобразования данных. `"depth"` нормализует значения глубины так, что близкие поверхности становятся яркими, а далёкие — тёмными, после чего результат копируется во все три цветовых канала. `"normals"` перемасштабирует значения в диапазон -1..1, нормализует их до поверхностных нормалей единичной длины и отображает обратно в 0..1. `"albedo"` применяет линейное преобразование в sRGB к значениям.| COMBO| Да| `"depth"`  
`"normals"`  
`"albedo"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Обработанное изображение в выбранном представлении: нормализованная глубина (оттенки серого, повторённые по трём каналам), поверхностные нормали единичной длины или альбедо sRGB.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MarigoldV2PostProcess/ru.md)

* * *

**Source fingerprint (SHA-256):** `848b29e2dfcd34c44cf9707b9b26cb13c18e82bb16618a15afbe477a1d620e1e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MarigoldV2PostProcess.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MarigoldV2PostProcess)

[Визуализировать Depth Anything 3](https://docs.comfy.org/ru/built-in-nodes/DA3Render)[Получить FoV из геометрии MoGe](https://docs.comfy.org/ru/built-in-nodes/MoGeGeometryToFOV)
