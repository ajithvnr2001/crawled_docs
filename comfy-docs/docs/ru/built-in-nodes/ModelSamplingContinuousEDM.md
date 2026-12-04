---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousEDM/
title: \u0412\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 Continuous EDM - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:45.805886+00:00
---

# Выборка модели Continuous EDM - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousEDM/

Patch

# Выборка модели Continuous EDM - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для улучшения возможностей сэмплирования модели путем интеграции методов непрерывного сэмплирования EDM (диффузионные модели на основе

Копировать страницуКопировать страницу

Этот узел предназначен для улучшения возможностей сэмплирования модели путем интеграции методов непрерывного сэмплирования EDM (диффузионные модели на основе энергии). Он позволяет динамически регулировать уровни шума в процессе сэмплирования модели, обеспечивая более точный контроль над качеством и разнообразием генерации.

## Входы

Параметр| Описание| Тип данных| Python dtype  
---|---|---|---  
`модель`| Модель, которую необходимо расширить возможностями непрерывного сэмплирования EDM. Служит основой для применения передовых методов сэмплирования.| `MODEL`| `torch.nn.Module`  
`выборка`| Определяет тип применяемого сэмплирования: ‘eps’ для эпсилон-сэмплирования или ‘v_prediction’ для предсказания скорости, что влияет на поведение модели в процессе сэмплирования.| COMBO[STRING]| `str`  
`sigma_max`| Максимальное значение сигмы для уровня шума, позволяющее задать верхнюю границу при внесении шума в процессе сэмплирования.| `FLOAT`| `float`  
`sigma_min`| Минимальное значение сигмы для уровня шума, устанавливающее нижний предел внесения шума, что влияет на точность сэмплирования модели.| `FLOAT`| `float`  
  
## Выходы

Параметр| Описание| Тип данных| Python dtype  
---|---|---|---  
`модель`| Улучшенная модель с интегрированными возможностями непрерывного сэмплирования EDM, готовая к дальнейшему использованию в задачах генерации.| MODEL| `torch.nn.Module`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingContinuousEDM/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingContinuousEDM.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingContinuousEDM)

[Выборка модели AuraFlow](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingAuraFlow)[Выборка модели Continuous V](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousV)
