---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousV/
title: \u0412\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 Continuous V - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:45.857017+00:00
---

# Выборка модели Continuous V - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousV/

Patch

# Выборка модели Continuous V - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelSamplingContinuousV изменяет поведение модели при сэмплировании, применяя непрерывное сэмплирование с V-предсказанием.

Копировать страницуКопировать страницу

Узел ModelSamplingContinuousV изменяет поведение модели при сэмплировании, применяя непрерывное сэмплирование с V-предсказанием. Он создает клон входной модели и настраивает его с пользовательскими минимальным и максимальным значениями сигмы для более точного контроля процесса сэмплирования.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`модель`| Входная модель, которую необходимо изменить с помощью непрерывного V-предсказания| MODEL| Да| -  
`выборка`| Применяемый метод сэмплирования; в настоящее время доступен только вариант V-предсказания (по умолчанию: `"v_prediction"`)| COMBO| Да| `"v_prediction"`  
`sigma_max`| Максимальное значение сигмы для сэмплирования (дополнительный параметр, по умолчанию: 500.0)| FLOAT| Да| 0.0 - 1000.0  
`sigma_min`| Минимальное значение сигмы для сэмплирования (дополнительный параметр, по умолчанию: 0.03)| FLOAT| Да| 0.0 - 1000.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Измененная модель с примененным непрерывным V-предсказанием| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingContinuousV/ru.md)

* * *

**Source fingerprint (SHA-256):** `8549be9dd2375374c20da7c74a756a90285716db0e52fed8a1a2b753cd6d75fe`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingContinuousV.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingContinuousV)

[Выборка модели Continuous EDM](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousEDM)[Дискретная выборка модели](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingDiscrete)
