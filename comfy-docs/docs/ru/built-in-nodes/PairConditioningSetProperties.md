---
url: https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetProperties/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u0441\u0432\u043e\u0439\u0441\u0442\u0432\u0430 \u043f\u0430\u0440 \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:47.989244+00:00
---

# Установить свойства пар кондиционирования - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetProperties/

Cond Pair

# Установить свойства пар кондиционирования - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PairConditioningSetProperties позволяет одновременно изменять свойства пар положительного и отрицательного кондиционирования.

Копировать страницуКопировать страницу

Узел **PairConditioningSetProperties** позволяет одновременно изменять свойства пар положительного и отрицательного кондиционирования. Он применяет корректировки силы, настройки области кондиционирования, а также дополнительные элементы управления маскированием или временными интервалами к обоим входам кондиционирования, возвращая измененные данные положительного и отрицательного кондиционирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`положительный_НОВЫЙ`| Входное положительное кондиционирование для изменения| CONDITIONING| Да| -  
`отрицательный_НОВЫЙ`| Входное отрицательное кондиционирование для изменения| CONDITIONING| Да| -  
`сила`| Множитель силы, применяемый к кондиционированию (по умолчанию: 1.0)| FLOAT| Да| 0.0 до 10.0  
`установить_область_условия`| Определяет способ расчета области кондиционирования (по умолчанию: “default”)| STRING| Да| ”default"  
"mask bounds”  
`маска`| Необязательная маска для ограничения области кондиционирования| MASK| Нет| -  
`хуки`| Необязательная группа хуков для расширенных модификаций кондиционирования| HOOKS| Нет| -  
`временные_шаги`| Необязательный диапазон временных шагов для ограничения времени применения кондиционирования| TIMESTEPS_RANGE| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`положительный`| Измененное положительное кондиционирование с примененными свойствами| CONDITIONING  
`отрицательный`| Измененное отрицательное кондиционирование с примененными свойствами| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PairConditioningSetProperties/ru.md)

* * *

**Source fingerprint (SHA-256):** `3f750c270665b4f3567790ab1ae0bdbfa176527d4f8d96cf10570a5c5deb9636`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PairConditioningSetProperties.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PairConditioningSetProperties)

[Объединение пар кондиционирования](https://docs.comfy.org/ru/built-in-nodes/PairConditioningCombine)[Установить свойства пар кондиционирования и объединить](https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetPropertiesAndCombine)
