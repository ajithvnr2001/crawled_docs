---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetPropertiesAndCombine/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u0441\u0432\u043e\u0439\u0441\u0442\u0432\u0430 \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f \u0438 \u043e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.914250+00:00
---

# Установить свойства кондиционирования и объединить - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetPropertiesAndCombine/

Cond Single

# Установить свойства кондиционирования и объединить - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ConditioningSetPropertiesAndCombine изменяет данные кондиционирования

Копировать страницуКопировать страницу

Узел ConditioningSetPropertiesAndCombine изменяет данные кондиционирования, применяя свойства из нового входа кондиционирования к существующему входу кондиционирования. Он объединяет два набора кондиционирования, контролируя силу нового кондиционирования и определяя способ применения области кондиционирования.

## Входы

Параметр| Описание| Тип данных| Тип входа| По умолчанию| Диапазон  
---|---|---|---|---|---  
`условие`| Исходные данные кондиционирования для изменения| CONDITIONING| Обязательный| -| -  
`новое_условие`| Новые данные кондиционирования, предоставляющие свойства для применения| CONDITIONING| Обязательный| -| -  
`сила`| Управляет интенсивностью свойств нового кондиционирования| FLOAT| Обязательный| 1.0| 0.0 - 10.0  
`установить_область_условия`| Определяет способ применения области кондиционирования| STRING| Обязательный| default| [“default”, “mask bounds”]  
`маска`| Необязательная маска для определения конкретных областей кондиционирования| MASK| Необязательный| -| -  
`хуки`| Необязательные функции-перехватчики для пользовательской обработки| HOOKS| Необязательный| -| -  
`временные_шаги`| Необязательный диапазон временных шагов для управления моментом применения кондиционирования| TIMESTEPS_RANGE| Необязательный| -| -  
  
**Примечание:** Если указана `mask`, параметр `set_cond_area` может использовать значение “mask bounds”, чтобы ограничить применение кондиционирования областями маски.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Объединенные данные кондиционирования с измененными свойствами| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningSetPropertiesAndCombine/ru.md)

* * *

**Source fingerprint (SHA-256):** `da57eeae428a103cbad77af063419ed0e85aeaa0b8805c8c197df27613477fa8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningSetPropertiesAndCombine.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningSetPropertiesAndCombine)

[Установить свойства кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetProperties)[Создать хук LoRA](https://docs.comfy.org/ru/built-in-nodes/CreateHookLora)
