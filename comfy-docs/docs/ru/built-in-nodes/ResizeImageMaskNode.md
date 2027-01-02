---
url: https://docs.comfy.org/ru/built-in-nodes/ResizeImageMaskNode/
title: \u0418\u0437\u043c\u0435\u043d\u0438\u0442\u044c \u0440\u0430\u0437\u043c\u0435\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f/\u043c\u0430\u0441\u043a\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:25.771697+00:00
---

# Изменить размер изображения/маски - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ResizeImageMaskNode/

изображение

# Изменить размер изображения/маски - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Resize Image/Mask предоставляет несколько методов изменения размеров входного изображения или маски.

Копировать страницуКопировать страницу

Узел Resize Image/Mask предоставляет несколько методов изменения размеров входного изображения или маски. Он может масштабировать по множителю, задавать конкретные размеры, подгонять под размер другого входа или регулировать на основе количества пикселей, используя различные методы интерполяции для обеспечения качества.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`input`| Изображение или маска, размер которых нужно изменить.| IMAGE или MASK| Да| Н/Д  
`resize_type`| Метод, используемый для определения нового размера. Обязательные параметры зависят от выбранного типа.| COMBO| Да| `SCALE_BY`  
`SCALE_DIMENSIONS`  
`SCALE_LONGER_DIMENSION`  
`SCALE_SHORTER_DIMENSION`  
`SCALE_WIDTH`  
`SCALE_HEIGHT`  
`SCALE_TOTAL_PIXELS`  
`MATCH_SIZE`  
`SCALE_TO_MULTIPLE`  
`STRETCH_TO_MULTIPLE`  
`multiplier`| Коэффициент масштабирования. Обязателен, когда `resize_type` имеет значение `SCALE_BY` (по умолчанию: 1.00).| FLOAT| Нет| от 0.01 до 8.0  
`width`| Целевая ширина в пикселях. Обязательна, когда `resize_type` имеет значение `SCALE_DIMENSIONS` или `SCALE_WIDTH` (по умолчанию: 512).| INT| Нет| от 0 до 16384  
`height`| Целевая высота в пикселях. Обязательна, когда `resize_type` имеет значение `SCALE_DIMENSIONS` или `SCALE_HEIGHT` (по умолчанию: 512).| INT| Нет| от 0 до 16384  
`crop`| Метод обрезки, применяемый, когда размеры не соответствуют соотношению сторон. Доступен только когда `resize_type` имеет значение `SCALE_DIMENSIONS` или `MATCH_SIZE` (по умолчанию: “center”).| COMBO| Нет| `"disabled"`  
`"center"`  
`longer_size`| Целевой размер длинной стороны изображения. Обязателен, когда `resize_type` имеет значение `SCALE_LONGER_DIMENSION` (по умолчанию: 512).| INT| Нет| от 0 до 16384  
`shorter_size`| Целевой размер короткой стороны изображения. Обязателен, когда `resize_type` имеет значение `SCALE_SHORTER_DIMENSION` (по умолчанию: 512).| INT| Нет| от 0 до 16384  
`megapixels`| Целевое общее количество мегапикселей. Обязательно, когда `resize_type` имеет значение `SCALE_TOTAL_PIXELS` (по умолчанию: 1.0).| FLOAT| Нет| от 0.01 до 16.0  
`match`| Изображение или маска, под размеры которых будет изменён размер входа. Обязателен, когда `resize_type` имеет значение `MATCH_SIZE`.| IMAGE или MASK| Нет| Н/Д  
`multiple`| Число, на которое должны делиться ширина и высота; полезно для выравнивания латентов (например, 8 или 64). Обязателен, когда `resize_type` имеет значение `SCALE_TO_MULTIPLE` или `STRETCH_TO_MULTIPLE` (по умолчанию: 8). `SCALE_TO_MULTIPLE` изменяет размер до значения, округлённого вниз до ближайшего кратного, которое никогда не превышает входной размер, и выполняет центральную обрезку до него; возвращает вход без изменений, если какое-либо измерение меньше `multiple`. `STRETCH_TO_MULTIPLE` уменьшает каждый размер до ближайшего кратного без обрезки, но никогда не ниже `multiple`. Размер меньше `multiple` увеличивается до `multiple`.| INT| Нет| от 1 до 16384  
`scale_method`| Алгоритм интерполяции, используемый для масштабирования (по умолчанию: “area”).| COMBO| Да| `"nearest-exact"`  
`"bilinear"`  
`"area"`  
`"bicubic"`  
`"lanczos"`  
`"ravu"`  
  
**Примечание:** Параметр `crop` доступен и актуален только когда `resize_type` установлен в `SCALE_DIMENSIONS` или `MATCH_SIZE`. При использовании `SCALE_WIDTH` или `SCALE_HEIGHT` другой размер автоматически масштабируется для сохранения исходного соотношения сторон.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`resized`| Изображение или маска с изменённым размером, соответствующие типу данных входа.| IMAGE или MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeImageMaskNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `6155e5d5d98a2c7b14099bb42f4234f8da1a0fe714a10c16096546fbf6ad0a8c`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ResizeImageMaskNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ResizeImageMaskNode)

[Предварительный просмотр изображения](https://docs.comfy.org/ru/built-in-nodes/PreviewImage)[Сохранить анимированный PNG](https://docs.comfy.org/ru/built-in-nodes/SaveAnimatedPNG)
