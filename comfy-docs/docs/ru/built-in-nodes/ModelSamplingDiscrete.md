---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingDiscrete/
title: \u0414\u0438\u0441\u043a\u0440\u0435\u0442\u043d\u0430\u044f \u0432\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.056485+00:00
---

# Дискретная выборка модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingDiscrete/

Patch

# Дискретная выборка модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для изменения поведения модели при семплировании путем применения дискретной стратегии семплирования.

Копировать страницуКопировать страницу

Этот узел предназначен для изменения поведения модели при семплировании путем применения дискретной стратегии семплирования. Он позволяет выбирать различные методы семплирования, такие как epsilon, v_prediction, lcm или x0, и опционально корректирует стратегию шумоподавления модели на основе настройки коэффициента шума при нулевой выборке (zsnr).

## Входы

Параметр| Описание| Тип данных| Python dtype  
---|---|---|---  
`модель`| Модель, к которой будет применена дискретная стратегия семплирования. Этот параметр имеет решающее значение, поскольку определяет базовую модель, которая будет модифицирована.| MODEL| `torch.nn.Module`  
`выборка`| Определяет метод дискретного семплирования, применяемый к модели. Выбор метода влияет на то, как модель генерирует образцы, предлагая различные стратегии семплирования.| COMBO[STRING]| `str`  
`zsnr`| Логический флаг, который при включении корректирует стратегию шумоподавления модели на основе коэффициента шума при нулевой выборке. Это может повлиять на качество и характеристики генерируемых образцов.| `BOOLEAN`| `bool`  
  
## Выходы

Параметр| Описание| Тип данных| Python dtype  
---|---|---|---  
`модель`| Модифицированная модель с примененной дискретной стратегией семплирования. Теперь эта модель способна генерировать образцы с использованием указанного метода и настроек.| MODEL| `torch.nn.Module`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingDiscrete/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingDiscrete.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingDiscrete)

[Выборка модели Continuous V](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousV)[RenormCFG](https://docs.comfy.org/ru/built-in-nodes/RenormCFG)
