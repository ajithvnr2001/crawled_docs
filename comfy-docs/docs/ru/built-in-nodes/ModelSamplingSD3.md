---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingSD3/
title: \u0412\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 SD3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.249676+00:00
---

# Выборка модели SD3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingSD3/

Stable Diffusion

# Выборка модели SD3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел применяет к модели настройки сэмплирования в стиле Stable Diffusion 3.

Копировать страницуКопировать страницу

Этот узел применяет к модели настройки сэмплирования в стиле Stable Diffusion 3. Он создаёт копию модели и заменяет её метод сэмплирования конфигурацией сэмплирования на основе потока, использующей заданное значение `shift`, которое управляет формой распределения сэмплирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Входная модель, к которой применяются параметры сэмплирования SD3| MODEL| Да| -  
`сдвиг`| Управляет параметром сдвига сэмплирования (по умолчанию: 3.0)| FLOAT| Да| 0.0 - 100.0 (шаг: 0.01)  
  
Примечание: Значение `shift` применяется вместе с фиксированным внутренним множителем 1000. Если у исходной модели есть настройка масштаба шума, это значение переносится в изменённую модель. Исходная модель не изменяется; возвращается клонированная и пропатченная копия.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Изменённая модель с применёнными параметрами сэмплирования SD3| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingSD3/ru.md)

* * *

**Source fingerprint (SHA-256):** `a77e38c2cebf6f21f841a953ec5c59096eaf60ffc205c24f34f635e54c5718cb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingSD3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingSD3)

[Выборка модели Stable Cascade](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingStableCascade)[SUPIRApply](https://docs.comfy.org/ru/built-in-nodes/SUPIRApply)
