---
url: https://docs.comfy.org/ru/built-in-nodes/BetaSamplingScheduler/
title: Scheduler \u0432\u044b\u0431\u043e\u0440\u043a\u0438 \u0411\u0435\u0442\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:07.589151+00:00
---

# Scheduler выборки Бета - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BetaSamplingScheduler/

Schedulers

# Scheduler выборки Бета - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел BetaSamplingScheduler генерирует последовательность уровней шума (сигм) для процесса сэмплирования с использованием бета-алгоритма планирования.

Копировать страницуКопировать страницу

Узел BetaSamplingScheduler генерирует последовательность уровней шума (сигм) для процесса сэмплирования с использованием бета-алгоритма планирования. Он принимает модель и параметры конфигурации для создания настраиваемого графика шума, который управляет процессом удаления шума при генерации изображений. Этот планировщик позволяет точно настраивать траекторию снижения шума с помощью параметров alpha и beta.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, используемая для сэмплирования, которая предоставляет объект сэмплирования модели| MODEL| Да| -  
`шаги`| Количество шагов сэмплирования, для которых генерируются сигмы (по умолчанию: 20)| INT| Да| 1 до 10000  
`альфа`| Параметр alpha для бета-планировщика, управляющий кривой планирования (по умолчанию: 0.6, дополнительный параметр)| FLOAT| Да| 0.0 до 50.0  
`бета`| Параметр beta для бета-планировщика, управляющий кривой планирования (по умолчанию: 0.6, дополнительный параметр)| FLOAT| Да| 0.0 до 50.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`SIGMAS`| Последовательность уровней шума (сигм), используемая в процессе сэмплирования| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BetaSamplingScheduler/ru.md)

* * *

**Source fingerprint (SHA-256):** `80adae3cbedff7fe544a1fbcf638af7965f1216e422931063ecf67da53ddff95`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BetaSamplingScheduler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BetaSamplingScheduler)

[Основной scheduler](https://docs.comfy.org/ru/built-in-nodes/BasicScheduler)[Экспоненциальный scheduler](https://docs.comfy.org/ru/built-in-nodes/ExponentialScheduler)
