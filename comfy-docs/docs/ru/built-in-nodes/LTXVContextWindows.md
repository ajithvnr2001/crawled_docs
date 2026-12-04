---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVContextWindows/
title: \u041e\u043a\u043d\u0430 \u043a\u043e\u043d\u0442\u0435\u043a\u0441\u0442\u0430 LTXV - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:33.550577+00:00
---

# Окна контекста LTXV - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVContextWindows/

Ltxv

# Окна контекста LTXV - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел задаёт контекстные окна для LTXV-подобных моделей во время сэмплирования.

Копировать страницуКопировать страницу

Этот узел задаёт контекстные окна для LTXV-подобных моделей во время сэмплирования. Он разделяет генерацию на перекрывающиеся окна, чтобы помочь управлять использованием памяти и улучшить временную согласованность.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, к которой нужно применить контекстные окна во время сэмплирования.| MODEL| Да| -  
`context_length`| Длина контекстного окна в реальных кадрах. Должна быть 8*n + 1. (по умолчанию: 145)| INT| Да| Минимум: 1  
Максимум: nodes.MAX_RESOLUTION  
Шаг: 8  
`context_overlap`| Перекрытие контекстного окна в реальных кадрах. (по умолчанию: 40)| INT| Да| Минимум: 0  
Шаг: 8  
`context_schedule`| Алгоритм планирования контекстных окон, зависящий от шага. (по умолчанию: “UNIFORM_STANDARD”)| COMBO| Да| `"STATIC_STANDARD"`  
`"UNIFORM_STANDARD"`  
`"UNIFORM_LOOPED"`  
`"BATCHED"`  
`context_stride`| Шаг контекстного окна; применимо только к равномерным расписаниям. (по умолчанию: 1)| INT| Да| Минимум: 1  
`closed_loop`| Замыкать ли цикл контекстного окна; применимо только к зацикленным расписаниям. (по умолчанию: False)| BOOLEAN| Да| True  
False  
`fuse_method`| Метод, используемый для объединения контекстных окон. Доступные варианты определяются `ContextFuseMethods.LIST_STATIC`. (по умолчанию: “PYRAMID”)| COMBO| Да| Определяется `ContextFuseMethods.LIST_STATIC`  
`freenoise`| Применять ли перемешивание шума FreeNoise; улучшает смешивание окон. (по умолчанию: True)| BOOLEAN| Да| True  
False  
`retain_first_frame`| Сохранять первый латентный кадр в каждом контекстном окне (может помочь сохранить исходный референс). (по умолчанию: False)| BOOLEAN| Да| True  
False  
`split_conds_to_windows`| Разделять ли несколько кондиционирований (созданных ConditionCombine) по каждому окну на основе индекса региона. (по умолчанию: False)| BOOLEAN| Да| True  
False  
  
**Примечание:** Значение `context_length` указывается в реальных кадрах и внутренне преобразуется в латентные кадры по формуле `((context_length - 1) // 8) + 1` с минимумом 1. Значение `context_overlap` также указывается в реальных кадрах и преобразуется в латентные кадры с помощью целочисленного деления на 8 с минимумом 0. Всплывающая подсказка для `context_length` указывает, что оно должно соответствовать шаблону 8*n + 1.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Модель с применёнными контекстными окнами для сэмплирования.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVContextWindows/ru.md)

* * *

**Source fingerprint (SHA-256):** `148649d0a938e08c932a163f5d7614332626fba37b8f79db7f92bbcf422e692f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVContextWindows.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVContextWindows)

[Сглаживание швов патчей HiDream-O1](https://docs.comfy.org/ru/built-in-nodes/HiDreamO1PatchSeamSmoothing)[Выборка модели LTXV](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingLTXV)
