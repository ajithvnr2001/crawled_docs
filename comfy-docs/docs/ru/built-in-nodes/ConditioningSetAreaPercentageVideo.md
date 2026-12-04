---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetAreaPercentageVideo/
title: \u0423\u0441\u043b\u043e\u0432\u043d\u044b\u0439\u041d\u0430\u0431\u043e\u0440\u041f\u0440\u043e\u0446\u0435\u043d\u0442\u041f\u043b\u043e\u0449\u0430\u0434\u0438\u0412\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.701732+00:00
---

# УсловныйНаборПроцентПлощадиВидео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetAreaPercentageVideo/

Transform

# УсловныйНаборПроцентПлощадиВидео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ConditioningSetAreaPercentageVideo изменяет данные кондиционирования, определяя конкретную область и временной регион для генерации видео.

Копировать страницуКопировать страницу

Узел ConditioningSetAreaPercentageVideo изменяет данные кондиционирования, определяя конкретную область и временной регион для генерации видео. Он использует процентные значения относительно общих размеров, чтобы задать положение, размер и длительность области, к которой применяется кондиционирование. Это полезно для фокусировки генерации на определённых частях видеопоследовательности.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`условие`| Данные кондиционирования, которые будут изменены| CONDITIONING| Да| -  
`ширина`| Ширина области в процентах от общей ширины (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`высота`| Высота области в процентах от общей высоты (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`временной`| Временная длительность области в процентах от общей длины видео (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`x`| Начальная горизонтальная позиция области в процентах (по умолчанию: 0.0)| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`y`| Начальная вертикальная позиция области в процентах (по умолчанию: 0.0)| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`z`| Начальная временная позиция области в процентах от временной шкалы видео (по умолчанию: 0.0)| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`сила`| Множитель силы, применяемый к кондиционированию в пределах заданной области (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 10.0 (шаг 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`conditioning`| Изменённые данные кондиционирования с применёнными заданной областью и настройками силы| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningSetAreaPercentageVideo/ru.md)

* * *

**Source fingerprint (SHA-256):** `9c5ddae6a2b1da5907fb52ef625eefb12b0b228fd3bd52c3033b5c4226d76150`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningSetAreaPercentageVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningSetAreaPercentageVideo)

[Кондиционирование (Установить область с процентом)](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetAreaPercentage)[Сила установки области кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetAreaStrength)
