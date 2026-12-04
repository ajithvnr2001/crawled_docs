---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetMask/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 (\u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u043c\u0430\u0441\u043a\u0443) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:15.231021+00:00
---

# Кондиционирование (Установить маску) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningSetMask/

Transform

# Кондиционирование (Установить маску) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для модификации conditioning генеративной модели путем применения маски с заданной силой воздействия к определенным областям.

Копировать страницуКопировать страницу

Этот узел предназначен для модификации conditioning генеративной модели путем применения маски с заданной силой воздействия к определенным областям. Он позволяет выполнять целенаправленные корректировки внутри conditioning, обеспечивая более точный контроль над процессом генерации.

## Входы

### Обязательные

Параметр| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Данные conditioning, подлежащие изменению. Служат основой для применения маски и корректировки силы воздействия.| CONDITIONING  
`маска`| Тензор маски, определяющий области внутри conditioning, которые необходимо изменить.| `MASK`  
`сила`| Сила воздействия маски на conditioning, позволяющая точно настроить применяемые изменения.| `FLOAT`  
`установить_область_условия`| Определяет, применяется ли эффект маски к области по умолчанию или ограничивается самой маской, предоставляя гибкость при выборе целевых областей.| COMBO[STRING]  
  
## Выходы

Параметр| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Измененные данные conditioning с примененными корректировками маски и силы воздействия.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningSetMask/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningSetMask.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningSetMask)

[Сила установки области кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetAreaStrength)[Установить диапазон временных шагов кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetTimestepRange)
