---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetDefaultCombine/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u0437\u043d\u0430\u0447\u0435\u043d\u0438\u0435 \u043f\u043e \u0443\u043c\u043e\u043b\u0447\u0430\u043d\u0438\u044e \u0434\u043b\u044f \u043e\u0431\u044a\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u044f \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.744950+00:00
---

# Установить значение по умолчанию для объединения кондиционирования - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetDefaultCombine/

Hooks

# Установить значение по умолчанию для объединения кондиционирования - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел объединяет основное входное кондиционирование с кондиционированием по умолчанию, используя систему на основе хуков.

Копировать страницуКопировать страницу

Этот узел объединяет основное входное кондиционирование с кондиционированием по умолчанию, используя систему на основе хуков. Он объединяет два источника кондиционирования в единый выходной сигнал, позволяя кондиционированию по умолчанию служить резервным или базовым вариантом, когда основное кондиционирование неполно.

## Входы

Параметр| Описание| Тип данных| Тип входа| По умолчанию| Диапазон  
---|---|---|---|---|---  
`условие`| Основное входное кондиционирование для обработки и объединения| CONDITIONING| Обязательный| -| -  
`условие_ПО_УМОЛЧАНИЮ`| Данные кондиционирования по умолчанию для объединения с основным кондиционированием| CONDITIONING| Обязательный| -| -  
`hooks`| Необязательная конфигурация хуков, управляющая обработкой и объединением данных кондиционирования| HOOKS| Необязательный| -| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Объединенные данные кондиционирования, полученные в результате слияния основного кондиционирования и кондиционирования по умолчанию| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningSetDefaultCombine/ru.md)

* * *

**Source fingerprint (SHA-256):** `5e6c95f454c7e262878cc362c6b199e01abff10f803c81afe6e76a317c30d039`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningSetDefaultCombine.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningSetDefaultCombine)

[Объединить хуки [8]](https://docs.comfy.org/ru/built-in-nodes/CombineHooks8)[Установить значение по умолчанию для объединения пар кондиционирования](https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetDefaultCombine)
