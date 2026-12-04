---
url: https://docs.comfy.org/ru/built-in-nodes/LoopResult/
title: LoopResult - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.481621+00:00
---

# LoopResult - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoopResult/

расширенный

# LoopResult - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

LoopResult — это выходной узел только для разработчиков, который отмечает точку закрытия блока цикла.

Копировать страницуКопировать страницу

LoopResult — это выходной узел только для разработчиков, который отмечает точку закрытия блока цикла. Он собирает значения, переданные в него по порядку (с именами `output0`, `output1` и так далее), и освобождает внешний блок выполнения, идентифицируемый по close ID. Поскольку определение отпечатков входных данных всегда возвращает NaN, узел считается всегда изменённым и перезапускается при каждом запуске.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`close_id`| Идентификатор закрываемого блока цикла; используется только первое значение из списка| STRING| Да| -  
`output0`, `output1`, …| Значения, собранные из блока цикла. Узел принимает любые дополнительные входы и собирает их в последовательном порядке, начиная с `output0`, останавливаясь на первом пропущенном индексе| Любой тип| Нет| -  
  
Примечание: Этот узел принимает все входы (`accept_all_inputs`). Любой вход, кроме `close_id`, рассматривается как собранное значение цикла и должен быть назван `output0`, `output1`, `output2` и т.д., без пропусков, чтобы быть включённым в результат.

## Выходы

Этот узел не возвращает никаких выходов. Он только освобождает внешний блок выполнения, связанный с `close_id`.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoopResult/ru.md)

* * *

**Source fingerprint (SHA-256):** `637f8a39b0e99e8d4453cfc482463bd14d909b710264021ac2c27fdcd68b6063`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoopResult.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoopResult)

[LoopProgress](https://docs.comfy.org/ru/built-in-nodes/LoopProgress)[SeedVR2ProgressiveSampler](https://docs.comfy.org/ru/built-in-nodes/SeedVR2ProgressiveSampler)
