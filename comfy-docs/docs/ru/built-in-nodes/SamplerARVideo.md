---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerARVideo/
title: Sampler AR Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:59.778029+00:00
---

# Sampler AR Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerARVideo/

Samplers

# Sampler AR Video - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Sampler AR Video предоставляет специализированный метод сэмплирования для авторегрессионных видеомоделей, таких как модели

Копировать страницуКопировать страницу

Узел Sampler AR Video предоставляет специализированный метод сэмплирования для авторегрессионных видеомоделей, таких как модели, использующие техники Causal Forcing или Self-Forcing. Он управляет всеми параметрами, связанными с авторегрессионным (AR) циклом, непосредственно в рабочем процессе, что упрощает настройку того, как модель генерирует видеокадры по одному шагу за раз.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`num_frame_per_block`| Кадры на авторегрессионный блок. Значение 1 означает, что модель генерирует по одному кадру за раз (покадрово), а значение 3 — что она генерирует три кадра вместе (блочно). Этот параметр должен соответствовать режиму обучения контрольной точки. По умолчанию: 1.| INT| Да| от 1 до 64  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`SAMPLER`| Сконфигурированный объект сэмплера, использующий функцию сэмплирования “ar_video” с указанными авторегрессионными параметрами.| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerARVideo/ru.md)

* * *

**Source fingerprint (SHA-256):** `9ec72f52f5b77746f1587e64966bfa6cfd80ce8bb40a4fcb267f5197d09189fc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerARVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerARVideo)

[Выбор KSampler](https://docs.comfy.org/ru/built-in-nodes/KSamplerSelect)[Адаптивный сэмплер DPM](https://docs.comfy.org/ru/built-in-nodes/SamplerDPMAdaptative)
