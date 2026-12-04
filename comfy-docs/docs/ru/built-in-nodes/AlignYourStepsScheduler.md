---
url: https://docs.comfy.org/ru/built-in-nodes/AlignYourStepsScheduler/
title: Scheduler \u0432\u044b\u0440\u0430\u0432\u043d\u0438\u0432\u0430\u043d\u0438\u044f \u0448\u0430\u0433\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.044103+00:00
---

# Scheduler выравнивания шагов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AlignYourStepsScheduler/

Schedulers

# Scheduler выравнивания шагов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел AlignYourStepsScheduler генерирует значения sigma (уровни шума) для процесса удаления шума на основе различных типов моделей.

Копировать страницуКопировать страницу

Узел AlignYourStepsScheduler генерирует значения sigma (уровни шума) для процесса удаления шума на основе различных типов моделей. Он рассчитывает подходящие уровни шума для каждого шага процесса сэмплирования и корректирует общее количество шагов в соответствии с параметром `denoise`, помогая согласовать шаги сэмплирования с конкретными требованиями различных диффузионных моделей.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`тип_модели`| Указывает тип модели, используемой для расчёта sigma (по умолчанию: “SD1”)| COMBO| Да| `"SD1"`  
`"SDXL"`  
`"SVD"`  
`шаги`| Общее количество шагов сэмплирования для генерации (по умолчанию: 10)| INT| Да| от 1 до 10000  
`шумоподавление`| Управляет степенью удаления шума из изображения, где 1.0 использует все шаги, а меньшие значения используют меньше шагов (по умолчанию: 1.0)| FLOAT| Да| от 0.0 до 1.0 (шаг: 0.01)  
  
Примечание: Каждый тип модели имеет встроенное расписание уровней шума, содержащее 11 значений sigma (для 10 шагов). Когда `denoise` равен 0.0, узел возвращает пустой тензор sigma. Когда `denoise` находится в диапазоне от 0.0 до 1.0, эффективное количество шагов рассчитывается как `round(steps × denoise)`, и используется только соответствующая последняя часть расписания sigma. Если запрошенное значение `steps` не совпадает с длиной встроенного расписания, уровни шума логлинейно интерполируются для соответствия запрошенному количеству шагов. Итоговое значение sigma всегда устанавливается равным 0.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sigmas`| Возвращает рассчитанные значения sigma для процесса удаления шума| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AlignYourStepsScheduler/ru.md)

* * *

**Source fingerprint (SHA-256):** `3adbe1016c1ff4b9b7ad3737f50b168f54444d4ca355488e60537d1136f85d3f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AlignYourStepsScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AlignYourStepsScheduler)

[VOIDSampler](https://docs.comfy.org/ru/built-in-nodes/VOIDSampler)[Основной scheduler](https://docs.comfy.org/ru/built-in-nodes/BasicScheduler)
