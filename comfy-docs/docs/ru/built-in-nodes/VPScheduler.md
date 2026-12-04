---
url: https://docs.comfy.org/ru/built-in-nodes/VPScheduler/
title: VPScheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.527683+00:00
---

# VPScheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VPScheduler/

Schedulers

# VPScheduler - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VPScheduler предназначен для генерации последовательности уровней шума (сигм) на основе метода планирования с сохранением дисперсии (VP).

Копировать страницуКопировать страницу

Узел VPScheduler предназначен для генерации последовательности уровней шума (сигм) на основе метода планирования с сохранением дисперсии (VP). Эта последовательность имеет решающее значение для управления процессом шумоподавления в диффузионных моделях, обеспечивая контролируемую генерацию изображений или других типов данных.

## Входные данные

Параметр| Описание| Тип данных  
---|---|---  
`шаги`| Определяет количество шагов в диффузионном процессе, влияя на детализацию генерируемых уровней шума.| INT  
`beta_d`| Определяет общее распределение уровней шума, влияя на дисперсию генерируемых уровней шума.| FLOAT  
`beta_min`| Задает минимальную границу для уровня шума, гарантируя, что шум не опустится ниже определенного порога.| FLOAT  
`eps_s`| Регулирует начальное значение эпсилон, уточняя начальный уровень шума в диффузионном процессе.| FLOAT  
  
## Выходные данные

Параметр| Описание| Тип данных  
---|---|---  
`sigmas`| Последовательность уровней шума (сигм), сгенерированная на основе метода планирования VP, используемая для управления процессом шумоподавления в диффузионных моделях.| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VPScheduler/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VPScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VPScheduler)

[Scheduler SDTurbo](https://docs.comfy.org/ru/built-in-nodes/SDTurboScheduler)[ExtendIntermediateSigmas](https://docs.comfy.org/ru/built-in-nodes/ExtendIntermediateSigmas)
