---
url: https://docs.comfy.org/ru/built-in-nodes/SetClipHooks/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u0445\u0443\u043a\u0438 CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.087933+00:00
---

# Установить хуки CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SetClipHooks/

Clip

# Установить хуки CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SetClipHooks позволяет применять пользовательские хуки к модели CLIP, обеспечивая расширенные модификации её поведения.

Копировать страницуКопировать страницу

Узел SetClipHooks позволяет применять пользовательские хуки к модели CLIP, обеспечивая расширенные модификации её поведения. Он может применять хуки к выходам кондиционирования и опционально включать функциональность планирования CLIP. Этот узел создает клонированную копию входной модели CLIP с примененными заданными конфигурациями хуков.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`клип`| Модель CLIP, к которой применяются хуки| CLIP| Да| -  
`применить_к_условиям`| Применять ли хуки к выходам кондиционирования (по умолчанию: True)| BOOLEAN| Да| -  
`schedule_clip`| Включить ли планирование CLIP (по умолчанию: False)| BOOLEAN| Да| -  
`хуки`| Необязательная группа хуков для применения к модели CLIP| HOOKS| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`клип`| Клонированная модель CLIP с примененными указанными хуками| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SetClipHooks/ru.md)

* * *

**Source fingerprint (SHA-256):** `904a878638c015bdce1983ae0c11a2b580b271090fca39edb304f6ed90c8c66d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SetClipHooks.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SetClipHooks)

[Тангенциальное демпфирование CFG](https://docs.comfy.org/ru/built-in-nodes/TCFG)[Объединение пар кондиционирования](https://docs.comfy.org/ru/built-in-nodes/PairConditioningCombine)
