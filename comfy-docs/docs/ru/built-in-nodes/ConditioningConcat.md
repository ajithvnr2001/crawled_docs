---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningConcat/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 (\u041a\u043e\u043d\u043a\u0430\u0442\u0435\u043d\u0430\u0446\u0438\u044f) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.486911+00:00
---

# Кондиционирование (Конкатенация) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningConcat/

Transform

# Кондиционирование (Конкатенация) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ConditioningConcat предназначен для конкатенации векторов conditioning, а именно — объединения вектора conditioningfrom в вектор conditioningto.

Копировать страницуКопировать страницу

Узел ConditioningConcat предназначен для конкатенации векторов conditioning, а именно — объединения вектора `conditioning_from` в вектор `conditioning_to`. Эта операция является основополагающей в сценариях, где необходимо объединить информацию conditioning из двух источников в единое представление.

## Входные параметры

Параметр| Описание| Comfy dtype  
---|---|---  
`условие_к`| Представляет основной набор векторов conditioning, к которому будут присоединены векторы `условие_от`. Служит базой для процесса конкатенации.| `CONDITIONING`  
`условие_от`| Содержит векторы conditioning, которые необходимо присоединить к векторам `условие_к`. Этот параметр позволяет интегрировать дополнительную информацию conditioning в существующий набор.| `CONDITIONING`  
  
## Выходные параметры

Параметр| Описание| Comfy dtype  
---|---|---  
`conditioning`| Результат — единый набор векторов conditioning, полученный в результате конкатенации векторов `условие_от` в векторы `условие_к`.| `CONDITIONING`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningConcat/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningConcat.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningConcat)

[StableZero123_Кондиционирование_Пакетное](https://docs.comfy.org/ru/built-in-nodes/StableZero123_Conditioning_Batched)[Conditioning (Multiply)](https://docs.comfy.org/ru/built-in-nodes/ConditioningMultiply)
