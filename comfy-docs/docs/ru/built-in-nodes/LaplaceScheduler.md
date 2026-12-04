---
url: https://docs.comfy.org/ru/built-in-nodes/LaplaceScheduler/
title: Scheduler \u041b\u0430\u043f\u043b\u0430\u0441\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:34.989937+00:00
---

# Scheduler Лапласа - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LaplaceScheduler/

Schedulers

# Scheduler Лапласа - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LaplaceScheduler генерирует последовательность значений sigma в соответствии с распределением Лапласа для использования в диффузионном сэмплировании.

Копировать страницуКопировать страницу

Узел LaplaceScheduler генерирует последовательность значений sigma в соответствии с распределением Лапласа для использования в диффузионном сэмплировании. Он создаёт график уровней шума, которые постепенно уменьшаются от максимального до минимального значения, используя параметры распределения Лапласа для управления этим процессом. Данный планировщик обычно применяется в пользовательских рабочих процессах сэмплирования для определения графика шума для диффузионных моделей.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`шаги`| Количество шагов сэмплирования в графике (по умолчанию: 20)| INT| Да| 1 до 10000  
`максимальное_сигма`| Максимальное значение sigma в начале графика (по умолчанию: 14.614642)| FLOAT| Да| 0.0 до 5000.0  
`минимальное_сигма`| Минимальное значение sigma в конце графика (по умолчанию: 0.0291675)| FLOAT| Да| 0.0 до 5000.0  
`мю`| Параметр среднего для распределения Лапласа (по умолчанию: 0.0)| FLOAT| Да| -10.0 до 10.0  
`бета`| Параметр масштаба для распределения Лапласа (по умолчанию: 0.5)| FLOAT| Да| 0.0 до 10.0  
  
Примечание: `sigma_max`, `sigma_min`, `mu` и `beta` являются дополнительными параметрами.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`SIGMAS`| Последовательность значений sigma, сформированная по графику распределения Лапласа| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LaplaceScheduler/ru.md)

* * *

**Source fingerprint (SHA-256):** `8e5ca00f4797f863a2cf8b9b115ec27beb7f65981cbb04eb036150402fc19389`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LaplaceScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LaplaceScheduler)

[Scheduler Карраса](https://docs.comfy.org/ru/built-in-nodes/KarrasScheduler)[Scheduler LTXV](https://docs.comfy.org/ru/built-in-nodes/LTXVScheduler)
