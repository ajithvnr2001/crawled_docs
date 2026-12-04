---
url: https://docs.comfy.org/ru/built-in-nodes/VOIDQuadmaskPreprocess/
title: VOIDQuadmaskPreprocess - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.434484+00:00
---

# VOIDQuadmaskPreprocess - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VOIDQuadmaskPreprocess/

Mask

# VOIDQuadmaskPreprocess - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VOIDQuadmaskPreprocess подготавливает маску для инпейнтинга VOID путем преобразования её в специальную четырёхуровневую “квадромаску”.

Копировать страницуКопировать страницу

## Обзор

Узел VOIDQuadmaskPreprocess подготавливает маску для инпейнтинга VOID путем преобразования её в специальную четырёхуровневую “квадромаску”. Он принимает входную маску, опционально расширяет основную область, затем квантует значения маски в четыре различных уровня, представляющих разные семантические области (основной объект, перекрытие, затронутая область и фон). В завершение маска инвертируется и нормализуется, так что выходные значения находятся в диапазоне [0, 1], где 1.0 указывает область для удаления, а 0.0 — область для сохранения.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`mask`| Входная маска для предварительной обработки.| MASK| Да| Н/Д  
`dilate_width`| Радиус расширения для основной области маски. Значение 0 означает отсутствие расширения. (по умолчанию: 0)| INT| Нет| от 0 до 50 (шаг: 1)  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`quadmask`| Предварительно обработанная квадромаска со значениями в диапазоне [0, 1], представляющая четыре дискретных уровня: 1.0 (основной объект для удаления), ~0.75 (перекрытие основного и затронутого), ~0.50 (затронутая область) и 0.0 (фон для сохранения).| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VOIDQuadmaskPreprocess/ru.md)

* * *

**Source fingerprint (SHA-256):** `12dc5ab215b80d81289942457ce2ddffcb9ec41fc738a53ca5fbf1e9181ed439`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VOIDQuadmaskPreprocess.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VOIDQuadmaskPreprocess)

[Пороговая маска](https://docs.comfy.org/ru/built-in-nodes/ThresholdMask)[Постобработка вывода SeedVR2](https://docs.comfy.org/ru/built-in-nodes/SeedVR2PostProcessing)
