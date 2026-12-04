---
url: https://docs.comfy.org/ru/built-in-nodes/SetHookKeyframes/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u043a\u043b\u044e\u0447\u0435\u0432\u044b\u0435 \u043a\u0430\u0434\u0440\u044b \u0445\u0443\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.238123+00:00
---

# Установить ключевые кадры хука - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SetHookKeyframes/

Scheduling

# Установить ключевые кадры хука - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Set Hook Keyframes позволяет применить планирование по ключевым кадрам к существующим группам хуков.

Копировать страницуКопировать страницу

Узел Set Hook Keyframes позволяет применить планирование по ключевым кадрам к существующим группам хуков. Он принимает группу хуков и, при необходимости, применяет информацию о времени ключевых кадров для управления моментом выполнения различных хуков в процессе генерации. Если ключевые кадры предоставлены, узел клонирует группу хуков и устанавливает временные метки ключевых кадров для всех хуков внутри группы.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`хуки`| Группа хуков, к которой будет применено планирование по ключевым кадрам| HOOKS| Да| -  
`ключевые_кадры_хука`| Необязательная группа ключевых кадров, содержащая информацию о времени выполнения хуков| HOOK_KEYFRAMES| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`хуки`| Модифицированная группа хуков с примененным планированием по ключевым кадрам (клонирована, если были предоставлены ключевые кадры)| HOOKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SetHookKeyframes/ru.md)

* * *

**Source fingerprint (SHA-256):** `48908e5247b18e5b7b1d894c2f1adcf6403e499125b0c3eb05978584b3d5759b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SetHookKeyframes.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SetHookKeyframes)

[Создать интерполированные ключевые кадры хука](https://docs.comfy.org/ru/built-in-nodes/CreateHookKeyframesInterpolated)[Диапазон временных шагов](https://docs.comfy.org/ru/built-in-nodes/ConditioningTimestepsRange)
