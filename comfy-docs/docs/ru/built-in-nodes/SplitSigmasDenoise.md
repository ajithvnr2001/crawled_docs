---
url: https://docs.comfy.org/ru/built-in-nodes/SplitSigmasDenoise/
title: \u0420\u0430\u0437\u0434\u0435\u043b\u0438\u0442\u044c \u0441\u0438\u0433\u043c\u044b \u0434\u043b\u044f \u0443\u0434\u0430\u043b\u0435\u043d\u0438\u044f \u0448\u0443\u043c\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:08.298449+00:00
---

# Разделить сигмы для удаления шума - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SplitSigmasDenoise/

Sigmas

# Разделить сигмы для удаления шума - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SplitSigmasDenoise делит последовательность значений сигм на две части на основе параметра силы шумоподавления.

Копировать страницуКопировать страницу

Узел SplitSigmasDenoise делит последовательность значений сигм на две части на основе параметра силы шумоподавления. Он разделяет входные сигмы на последовательности высоких и низких сигм, где точка разделения определяется умножением общего количества шагов (на единицу меньше числа значений сигм) на коэффициент `denoise`. Это позволяет разделить расписание шума на различные диапазоны интенсивности для специализированной обработки.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`сигмы`| Входная последовательность значений сигм, представляющая расписание шума| SIGMAS| Да| -  
`шумоподавление`| Коэффициент силы шумоподавления, определяющий, где разделить последовательность сигм (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 1.0 (шаг: 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`high_sigmas`| Первая часть последовательности сигм, содержащая более высокие значения сигм до точки разделения| SIGMAS  
`low_sigmas`| Вторая часть последовательности сигм, содержащая более низкие значения сигм начиная с точки разделения| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitSigmasDenoise/ru.md)

* * *

**Source fingerprint (SHA-256):** `6198cdbc07b5c9aacf1137a5d6350e090ffd14050abbcc37ff79ff5e975a8c20`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SplitSigmasDenoise.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SplitSigmasDenoise)

[Разделить сигмы](https://docs.comfy.org/ru/built-in-nodes/SplitSigmas)[KSampler](https://docs.comfy.org/ru/built-in-nodes/KSampler)
