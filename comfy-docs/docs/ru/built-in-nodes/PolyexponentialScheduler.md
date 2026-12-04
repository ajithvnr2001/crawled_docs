---
url: https://docs.comfy.org/ru/built-in-nodes/PolyexponentialScheduler/
title: \u041f\u043e\u043b\u0438\u044d\u043a\u0441\u043f\u043e\u043d\u0435\u043d\u0446\u0438\u0430\u043b\u044c\u043d\u044b\u0439 scheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:49.606280+00:00
---

# Полиэкспоненциальный scheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PolyexponentialScheduler/

Schedulers

# Полиэкспоненциальный scheduler - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PolyexponentialScheduler предназначен для генерации последовательности уровней шума (сигм) на основе полиэкспоненциального расписания шума.

Копировать страницуКопировать страницу

Узел PolyexponentialScheduler предназначен для генерации последовательности уровней шума (сигм) на основе полиэкспоненциального расписания шума. Это расписание представляет собой полиномиальную функцию от логарифма сигмы, что обеспечивает гибкую и настраиваемую прогрессию уровней шума на протяжении всего процесса диффузии.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`шаги`| Определяет количество шагов в процессе диффузии, влияя на детализацию генерируемых уровней шума.| INT  
`макс_сигма`| Максимальный уровень шума, задающий верхнюю границу расписания шума.| FLOAT  
`мин_сигма`| Минимальный уровень шума, задающий нижнюю границу расписания шума.| FLOAT  
`ро`| Параметр, управляющий формой полиэкспоненциального расписания шума, влияющий на то, как уровни шума прогрессируют между минимальным и максимальным значениями.| FLOAT  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`sigmas`| Выходные данные представляют собой последовательность уровней шума (сигм), настроенную под указанное полиэкспоненциальное расписание шума.| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PolyexponentialScheduler/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PolyexponentialScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PolyexponentialScheduler)

[OptimalStepsScheduler](https://docs.comfy.org/ru/built-in-nodes/OptimalStepsScheduler)[Scheduler SDTurbo](https://docs.comfy.org/ru/built-in-nodes/SDTurboScheduler)
