---
url: https://docs.comfy.org/ru/built-in-nodes/LazyCache/
title: \u041b\u0435\u043d\u0438\u0432\u044b\u0439 \u043a\u044d\u0448 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.832590+00:00
---

# Ленивый кэш - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LazyCache/

Debug

# Ленивый кэш - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

LazyCache — экспериментальная, неофициальная версия EasyCache, которая добавляет кэширование во время сэмплирования, чтобы сократить вычисления.

Копировать страницуКопировать страницу

LazyCache — экспериментальная, неофициальная версия EasyCache, которая добавляет кэширование во время сэмплирования, чтобы сократить вычисления. Она разработана для универсальной совместимости с моделями в ComfyUI, хотя обычно работает хуже, чем EasyCache, и может работать лучше лишь в редких случаях.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой нужно добавить LazyCache.| MODEL| Да| -  
`порог повторного использования`| Порог повторного использования кэшированных шагов. По умолчанию: 0.2.| FLOAT| Да| 0.0 - 3.0 (шаг 0.01)  
`start_percent`| Относительный шаг сэмплирования, с которого начинается использование LazyCache. По умолчанию: 0.15.| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`end_percent`| Относительный шаг сэмплирования, на котором заканчивается использование LazyCache. По умолчанию: 0.95.| FLOAT| Да| 0.0 - 1.0 (шаг 0.01)  
`verbose`| Выводить ли подробную информацию в журнал. По умолчанию: False.| BOOLEAN| Да| -  
  
Примечание: `reuse_threshold`, `start_percent`, `end_percent` и `verbose` отмечены как расширенные входы.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модель с добавленной функциональностью LazyCache.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LazyCache/ru.md)

* * *

**Source fingerprint (SHA-256):** `78f9c13473567e068fc2be35b2f8f5aa459d43d3f13300a6ea858af98d3e2a44`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LazyCache.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LazyCache)

[EasyCache](https://docs.comfy.org/ru/built-in-nodes/EasyCache)[ModelComputeDtype](https://docs.comfy.org/ru/built-in-nodes/ModelComputeDtype)
