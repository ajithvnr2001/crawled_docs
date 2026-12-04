---
url: https://docs.comfy.org/ru/built-in-nodes/ExponentialScheduler/
title: \u042d\u043a\u0441\u043f\u043e\u043d\u0435\u043d\u0446\u0438\u0430\u043b\u044c\u043d\u044b\u0439 scheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.337599+00:00
---

# Экспоненциальный scheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ExponentialScheduler/

Schedulers

# Экспоненциальный scheduler - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ExponentialScheduler предназначен для генерации последовательности значений сигма по экспоненциальному закону для процессов диффузионной семплирования.

Копировать страницуКопировать страницу

Узел `ExponentialScheduler` предназначен для генерации последовательности значений сигма по экспоненциальному закону для процессов диффузионной семплирования. Он предоставляет настраиваемый подход к управлению уровнями шума, применяемыми на каждом этапе диффузионного процесса, что позволяет точно настраивать поведение семплирования.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`шаги`| Определяет количество шагов в диффузионном процессе. Влияет на длину генерируемой последовательности сигма и, следовательно, на детализацию применения шума.| INT  
`sigma_max`| Задает максимальное значение сигма, устанавливая верхний предел интенсивности шума в диффузионном процессе. Играет ключевую роль в определении диапазона применяемых уровней шума.| FLOAT  
`sigma_min`| Устанавливает минимальное значение сигма, определяя нижнюю границу интенсивности шума. Этот параметр помогает точно настроить начальную точку применения шума.| FLOAT  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`sigmas`| Последовательность значений сигма, сгенерированная по экспоненциальному закону. Эти значения используются для управления уровнями шума на каждом этапе диффузионного процесса.| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ExponentialScheduler/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ExponentialScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ExponentialScheduler)

[Scheduler выборки Бета](https://docs.comfy.org/ru/built-in-nodes/BetaSamplingScheduler)[Flux2Scheduler](https://docs.comfy.org/ru/built-in-nodes/Flux2Scheduler)
