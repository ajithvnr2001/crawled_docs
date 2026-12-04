---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_2S_Ancestral/
title: \u0421\u044d\u043c\u043f\u043b\u0435\u0440 DPMPP_2S_Ancestral - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:00.492958+00:00
---

# Сэмплер DPMPP_2S_Ancestral - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_2S_Ancestral/

Samplers

# Сэмплер DPMPP_2S_Ancestral - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SamplerDPMPP2SAncestral создаёт сэмплер, использующий метод сэмплирования DPM++ 2S Ancestral для генерации изображений.

Копировать страницуКопировать страницу

Узел SamplerDPMPP_2S_Ancestral создаёт сэмплер, использующий метод сэмплирования DPM++ 2S Ancestral для генерации изображений. Этот сэмплер сочетает детерминированные и стохастические элементы, чтобы получать разнообразные результаты при сохранении некоторой согласованности. Он позволяет управлять случайностью и уровнем шума в процессе сэмплирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`eta`| Управляет количеством стохастического шума, добавляемого во время сэмплирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 100.0  
`s_noise`| Управляет масштабом шума, применяемого в процессе сэмплирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 100.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sampler`| Возвращает настроенный объект сэмплера, который можно использовать в конвейере сэмплирования| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerDPMPP_2S_Ancestral/ru.md)

* * *

**Source fingerprint (SHA-256):** `8d20ec21e6c699965753413d9ef8b6191553c4b7b606d93c10470aa9d988a308`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerDPMPP_2S_Ancestral.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerDPMPP_2S_Ancestral)

[Сэмплер DPMPP_2M_SDE](https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_2M_SDE)[Сэмплер DPMPP_3M_SDE](https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_3M_SDE)
