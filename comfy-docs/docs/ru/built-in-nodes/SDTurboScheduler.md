---
url: https://docs.comfy.org/ru/built-in-nodes/SDTurboScheduler/
title: Scheduler SDTurbo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:59.393499+00:00
---

# Scheduler SDTurbo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SDTurboScheduler/

Schedulers

# Scheduler SDTurbo - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

SDTurboScheduler предназначен для генерации последовательности значений сигма для дискретизации изображений

Копировать страницуКопировать страницу

SDTurboScheduler предназначен для генерации последовательности значений сигма для дискретизации изображений, корректируя последовательность на основе уровня шумоподавления и указанного количества шагов. Он использует возможности дискретизации конкретной модели для получения этих значений сигма, которые имеют решающее значение для управления процессом шумоподавления во время генерации изображений.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`модель`| Параметр model указывает генеративную модель, используемую для генерации значений сигма. Он важен для определения конкретного поведения дискретизации и возможностей планировщика.| `MODEL`  
`шаги`| Параметр steps определяет длину генерируемой последовательности сигма, напрямую влияя на детализацию процесса шумоподавления.| `INT`  
`шумоподавление`| Параметр denoise регулирует начальную точку последовательности сигма, обеспечивая более точный контроль над уровнем шумоподавления, применяемого при генерации изображений.| `FLOAT`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`sigmas`| Последовательность значений сигма, сгенерированная на основе указанной модели, количества шагов и уровня шумоподавления. Эти значения необходимы для управления процессом шумоподавления при генерации изображений.| `SIGMAS`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SDTurboScheduler/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SDTurboScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SDTurboScheduler)

[Полиэкспоненциальный scheduler](https://docs.comfy.org/ru/built-in-nodes/PolyexponentialScheduler)[VPScheduler](https://docs.comfy.org/ru/built-in-nodes/VPScheduler)
