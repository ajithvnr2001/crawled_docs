---
url: https://docs.comfy.org/ru/built-in-nodes/ResizeImageMaskNode/
title: \u0418\u0437\u043c\u0435\u043d\u0438\u0442\u044c \u0440\u0430\u0437\u043c\u0435\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f/\u043c\u0430\u0441\u043a\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:56.202244+00:00
---

# Изменить размер изображения/маски - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ResizeImageMaskNode/

изображение

# Изменить размер изображения/маски - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел «Изменение размера изображения/маски» предоставляет несколько способов изменения размеров входного изображения или маски.

Копировать страницуКопировать страницу

Узел «Изменение размера изображения/маски» предоставляет несколько способов изменения размеров входного изображения или маски. Он может масштабировать с помощью множителя, задавать конкретные размеры, подгонять под размер другого входного элемента или изменять на основе количества пикселей, используя различные методы интерполяции для обеспечения качества.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`input`| Изображение или маска, размер которых необходимо изменить.| IMAGE или MASK| Да| Н/Д  
`resize_type`| Метод, используемый для определения нового размера. Требуемые параметры меняются в зависимости от выбранного типа.| COMBO| Да| `SCALE_BY`  
`SCALE_DIMENSIONS`  
`SCALE_LONGER_DIMENSION`  
`SCALE_SHORTER_DIMENSION`  
`SCALE_WIDTH`  
`SCALE_HEIGHT`  
`SCALE_TOTAL_PIXELS`  
`MATCH_SIZE`  
`SCALE_TO_MULTIPLE`  
`multiplier`| Коэффициент масштабирования. Требуется, когда `resize_type` имеет значение `SCALE_BY` (по умолчанию: 1.00).| FLOAT| Нет| от 0.01 до 8.0  
`width`| Целевая ширина в пикселях. Требуется, когда `resize_type` имеет значение `SCALE_DIMENSIONS` или `SCALE_WIDTH` (по умолчанию: 512).| INT| Нет| от 0 до 8192  
`height`| Целевая высота в пикселях. Требуется, когда `resize_type` имеет значение `SCALE_DIMENSIONS` или `SCALE_HEIGHT` (по умолчанию: 512).| INT| Нет| от 0 до 8192  
`crop`| Метод кадрирования, применяемый, когда размеры не соответствуют соотношению сторон. Доступен только когда `resize_type` имеет значение `SCALE_DIMENSIONS` или `MATCH_SIZE` (по умолчанию: “center”).| COMBO| Нет| `"disabled"`  
`"center"`  
`longer_size`| Целевой размер для длинной стороны изображения. Требуется, когда `resize_type` имеет значение `SCALE_LONGER_DIMENSION` (по умолчанию: 512).| INT| Нет| от 0 до 8192  
`shorter_size`| Целевой размер для короткой стороны изображения. Требуется, когда `resize_type` имеет значение `SCALE_SHORTER_DIMENSION` (по умолчанию: 512).| INT| Нет| от 0 до 8192  
`megapixels`| Целевое общее количество мегапикселей. Требуется, когда `resize_type` имеет значение `SCALE_TOTAL_PIXELS` (по умолчанию: 1.0).| FLOAT| Нет| от 0.01 до 16.0  
`match`| Изображение или маска, под размер которых будет изменен входной элемент. Требуется, когда `resize_type` имеет значение `MATCH_SIZE`.| IMAGE или MASK| Нет| Н/Д  
`multiple`| Число, на которое делятся ширина и высота после изменения размера; полезно для выравнивания латентов (например, 8 или 64). Требуется, когда `resize_type` имеет значение `SCALE_TO_MULTIPLE` (по умолчанию: 8).| INT| Нет| от 1 до 8192  
`scale_method`| Алгоритм интерполяции, используемый для масштабирования (по умолчанию: “area”).| COMBO| Да| `"nearest-exact"`  
`"bilinear"`  
`"area"`  
`"bicubic"`  
`"lanczos"`  
  
**Примечание:** Параметр `crop` доступен и актуален только когда для `resize_type` установлено значение `SCALE_DIMENSIONS` или `MATCH_SIZE`. При использовании `SCALE_WIDTH` или `SCALE_HEIGHT` другое измерение автоматически масштабируется для сохранения исходного соотношения сторон.

## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`resized`| Измененное изображение или маска, соответствующие типу данных входного элемента.| IMAGE или MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeImageMaskNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `774795dae382b2baf828a1cbd8b860bad2e9c2977f9555d4ea1b282c8f8b0e12`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ResizeImageMaskNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ResizeImageMaskNode)

[Предварительный просмотр изображения](https://docs.comfy.org/ru/built-in-nodes/PreviewImage)[Сохранить анимированный PNG](https://docs.comfy.org/ru/built-in-nodes/SaveAnimatedPNG)
