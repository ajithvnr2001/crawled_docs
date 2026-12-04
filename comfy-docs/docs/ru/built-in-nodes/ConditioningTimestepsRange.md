---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningTimestepsRange/
title: \u0414\u0438\u0430\u043f\u0430\u0437\u043e\u043d \u0432\u0440\u0435\u043c\u0435\u043d\u043d\u044b\u0445 \u0448\u0430\u0433\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:15.074192+00:00
---

# Диапазон временных шагов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningTimestepsRange/

Hooks

# Диапазон временных шагов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ConditioningTimestepsRange создаёт три отдельных диапазона временных шагов для управления моментом применения эффектов кондиционирования в процессе

Копировать страницуКопировать страницу

Узел ConditioningTimestepsRange создаёт три отдельных диапазона временных шагов для управления моментом применения эффектов кондиционирования в процессе генерации. Он принимает начальное и конечное процентные значения и делит весь диапазон временных шагов (от 0.0 до 1.0) на три сегмента: основной диапазон между указанными процентами, диапазон до начального процента и диапазон после конечного процента.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`процент_начала`| Начальный процент диапазона временных шагов (по умолчанию: 0.0)| FLOAT| Да| 0.0 - 1.0  
`процент_конца`| Конечный процент диапазона временных шагов (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 1.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`TIMESTEPS_RANGE`| Основной диапазон временных шагов, заданный параметрами start_percent и end_percent| TIMESTEPS_RANGE  
`BEFORE_RANGE`| Диапазон временных шагов от 0.0 до start_percent| TIMESTEPS_RANGE  
`AFTER_RANGE`| Диапазон временных шагов от end_percent до 1.0| TIMESTEPS_RANGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningTimestepsRange/ru.md)

* * *

**Source fingerprint (SHA-256):** `dee21b5ac80fabdeacf3f4a985550fff795702e02911400ae49a97baae834e5e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningTimestepsRange.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningTimestepsRange)

[Установить ключевые кадры хука](https://docs.comfy.org/ru/built-in-nodes/SetHookKeyframes)[Объединить хуки [2]](https://docs.comfy.org/ru/built-in-nodes/CombineHooks2)
