---
url: https://docs.comfy.org/ru/built-in-nodes/PrimitiveBoundingBox/
title: \u0413\u0440\u0430\u043d\u0438\u0446\u044b (Bounding Box) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:50.102505+00:00
---

# Границы (Bounding Box) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PrimitiveBoundingBox/

Primitive

# Границы (Bounding Box) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PrimitiveBoundingBox создает простую прямоугольную область, определяемую ее положением и размером.

Копировать страницуКопировать страницу

Узел PrimitiveBoundingBox создает простую прямоугольную область, определяемую ее положением и размером. Он принимает координаты X и Y для верхнего левого угла, а также значения ширины и высоты, и выводит структуру данных ограничивающей рамки, которая может использоваться другими узлами в рабочем процессе.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`x`| X-координата верхнего левого угла ограничивающей рамки (по умолчанию: 0).| INT| Да| от 0 до 16384  
`y`| Y-координата верхнего левого угла ограничивающей рамки (по умолчанию: 0).| INT| Да| от 0 до 16384  
`ширина`| Ширина ограничивающей рамки (по умолчанию: 512).| INT| Да| от 1 до 16384  
`высота`| Высота ограничивающей рамки (по умолчанию: 512).| INT| Да| от 1 до 16384  
  
Примечание: все максимальные значения соответствуют константе MAX_RESOLUTION в ComfyUI, которая определяет наибольшее измерение изображения, принимаемое узлом.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`bounding_box`| Структура данных, содержащая свойства `x`, `y`, `width` и `height` заданного прямоугольника.| BOUNDING_BOX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrimitiveBoundingBox/ru.md)

* * *

**Source fingerprint (SHA-256):** `dc50286b09b8aaf7ff21eb699b9a04317f099b3deedb6cb7d4a1ec7668edeb97`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PrimitiveBoundingBox.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PrimitiveBoundingBox)

[Булево значение](https://docs.comfy.org/ru/built-in-nodes/PrimitiveBoolean)[Число с плавающей запятой](https://docs.comfy.org/ru/built-in-nodes/PrimitiveFloat)
