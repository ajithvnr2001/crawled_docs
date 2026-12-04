---
url: https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetPropertiesAndCombine/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u0441\u0432\u043e\u0439\u0441\u0442\u0432\u0430 \u043f\u0430\u0440 \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f \u0438 \u043e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:47.795593+00:00
---

# Установить свойства пар кондиционирования и объединить - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetPropertiesAndCombine/

Cond Pair

# Установить свойства пар кондиционирования и объединить - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PairConditioningSetPropertiesAndCombine изменяет и объединяет пары кондиционирования

Копировать страницуКопировать страницу

Узел **PairConditioningSetPropertiesAndCombine** изменяет и объединяет пары кондиционирования, применяя новые данные кондиционирования к существующим положительным и отрицательным входам кондиционирования. Он позволяет регулировать силу применяемого кондиционирования и управлять тем, как задается область кондиционирования. Этот узел особенно полезен для продвинутых рабочих процессов манипуляции кондиционированием, где требуется смешивать несколько источников кондиционирования вместе.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`положительный`| Исходный положительный вход кондиционирования| CONDITIONING| Да| -  
`отрицательный`| Исходный отрицательный вход кондиционирования| CONDITIONING| Да| -  
`положительный_НОВЫЙ`| Новое положительное кондиционирование для применения| CONDITIONING| Да| -  
`отрицательный_НОВЫЙ`| Новое отрицательное кондиционирование для применения| CONDITIONING| Да| -  
`сила`| Коэффициент силы для применения нового кондиционирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 до 10.0  
`установить_область_условия`| Управляет тем, как применяется область кондиционирования (по умолчанию: “default”)| STRING| Да| ”default"  
"mask bounds”  
`маска`| Необязательная маска для ограничения области применения кондиционирования| MASK| Нет| -  
`хуки`| Необязательная группа хуков для расширенного управления| HOOKS| Нет| -  
`временные_шаги`| Необязательная спецификация диапазона временных шагов| TIMESTEPS_RANGE| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`положительный`| Объединенный положительный выход кондиционирования| CONDITIONING  
`отрицательный`| Объединенный отрицательный выход кондиционирования| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PairConditioningSetPropertiesAndCombine/ru.md)

* * *

**Source fingerprint (SHA-256):** `d434fdc1ccbe3ddee6293a6300cc55d30cb5bf357025b26777791746f51e755e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PairConditioningSetPropertiesAndCombine.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PairConditioningSetPropertiesAndCombine)

[Установить свойства пар кондиционирования](https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetProperties)[Установить свойства кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetProperties)
