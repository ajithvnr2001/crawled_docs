---
url: https://docs.comfy.org/ru/built-in-nodes/KarrasScheduler/
title: Scheduler \u041a\u0430\u0440\u0440\u0430\u0441\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:30.451253+00:00
---

# Scheduler Карраса - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KarrasScheduler/

Schedulers

# Scheduler Карраса - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел KarrasScheduler предназначен для генерации последовательности уровней шума (сигм) на основе расписания шума, предложенного Каррасом и соавт. (2022).

Копировать страницуКопировать страницу

Узел KarrasScheduler предназначен для генерации последовательности уровней шума (сигм) на основе расписания шума, предложенного Каррасом и соавт. (2022). Этот планировщик полезен для управления процессом диффузии в генеративных моделях, позволяя выполнять точную настройку уровней шума, применяемых на каждом этапе генерации.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`шаги`| Определяет количество шагов в расписании шума, влияя на детализацию генерируемой последовательности сигм.| INT  
`максимальное_сигма`| Максимальное значение сигмы в расписании шума, задающее верхнюю границу уровней шума.| FLOAT  
`минимальное_сигма`| Минимальное значение сигмы в расписании шума, задающее нижнюю границу уровней шума.| FLOAT  
`ро`| Параметр, управляющий формой кривой расписания шума, влияющий на то, как уровни шума изменяются от sigma_min до sigma_max.| FLOAT  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`sigmas`| Сгенерированная последовательность уровней шума (сигм) в соответствии с расписанием шума Карраса и соавт. (2022).| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KarrasScheduler/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KarrasScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KarrasScheduler)

[Планировщик Ideogram 4](https://docs.comfy.org/ru/built-in-nodes/Ideogram4Scheduler)[Scheduler Лапласа](https://docs.comfy.org/ru/built-in-nodes/LaplaceScheduler)
