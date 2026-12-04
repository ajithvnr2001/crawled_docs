---
url: https://docs.comfy.org/ru/built-in-nodes/DA3Render/
title: \u0412\u0438\u0437\u0443\u0430\u043b\u0438\u0437\u0438\u0440\u043e\u0432\u0430\u0442\u044c Depth Anything 3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.838117+00:00
---

# Визуализировать Depth Anything 3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DA3Render/

Geometry Estimation

# Визуализировать Depth Anything 3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создает визуализацию на основе данных геометрии Depth Anything 3.

Копировать страницуКопировать страницу

Этот узел создает визуализацию на основе данных геометрии Depth Anything 3. В зависимости от выбранного режима вывода он может создавать карты глубины, карты уверенности или маски неба.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`da3_geometry`| Пакет данных геометрии Depth Anything 3, содержащий тензоры глубины, а также опционально неба и уверенности| DA3_GEOMETRY| Да| -  
`output`| Тип визуализации для рендеринга.  
\- depth: нормализованное полутоновое изображение глубины.  
\- depth_colored: глубина, отображённая через цветовую карту Turbo.  
\- sky_mask: вероятность неба в [0, 1] (только для моделей Mono/Metric).  
\- confidence: нормализованная уверенность глубины (только для моделей Small/Base).| COMBO| Да| ”depth"  
"depth_colored"  
"sky_mask"  
"confidence”  
  
### Подпараметры для вариантов `output`

Когда `output` установлен в `"depth"` или `"depth_colored"`:

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`normalization`| Метод нормализации глубины.  
\- v2_style: нормализация по среднему/стандартному отклонению для перцептивно сбалансированных результатов (по умолчанию).  
\- min_max: растягивает весь диапазон глубины до [0, 1] для максимального контраста.  
\- raw: без масштабирования, сохраняет метрические единицы для модели Metric.| COMBO| Да| ”v2_style"  
"min_max"  
"raw”  
`apply_sky_clip`| Обрезать глубину области неба до 99-го перцентиля глубины переднего плана перед нормализацией. Требует наличия ключа sky во входных данных da3_geometry (только для моделей Mono/Metric). По умолчанию: False| BOOLEAN| Да| True  
False  
  
Когда `output` установлен в `"sky_mask"`:

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`colored`| Применить цветовую карту Turbo к маске неба. По умолчанию: False| BOOLEAN| Да| True  
False  
  
Когда `output` установлен в `"confidence"`:

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`colored`| Применить цветовую карту Turbo к карте уверенности. По умолчанию: False| BOOLEAN| Да| True  
False  
  
### Ограничения параметров

  * Когда `apply_sky_clip` установлен в True, входные данные `da3_geometry` должны содержать тензор неба. Это доступно только при использовании моделей Mono или Metric. Если тензор неба отсутствует, узел выдаст ошибку.
  * Вариант вывода `sky_mask` требует наличия тензора неба во входных данных `da3_geometry`. Это доступно только с моделями Mono или Metric.
  * Вариант вывода `confidence` требует наличия тензора уверенности во входных данных `da3_geometry`. Это доступно только с моделями Small или Base.



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Визуализация в виде тензора изображения. Для выходов глубины возвращает карту глубины в оттенках серого или цветную. Для sky_mask и confidence возвращает визуализацию в оттенках серого или цветную в зависимости от параметра colored.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DA3Render/ru.md)

* * *

**Source fingerprint (SHA-256):** `54d4cde95a916cac26c8a2e19c5623e794d46c0d7652f1c8204f9f2a0deabe0c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DA3Render.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DA3Render)

[Запустить Depth Anything 3](https://docs.comfy.org/ru/built-in-nodes/DA3Inference)[Постобработка Marigold V2](https://docs.comfy.org/ru/built-in-nodes/MarigoldV2PostProcess)
