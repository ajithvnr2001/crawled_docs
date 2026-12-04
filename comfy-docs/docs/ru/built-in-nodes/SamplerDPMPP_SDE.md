---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_SDE/
title: \u0421\u044d\u043c\u043f\u043b\u0435\u0440 DPMPP_SDE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:02.018940+00:00
---

# Сэмплер DPMPP_SDE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_SDE/

Samplers

# Сэмплер DPMPP_SDE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

SamplerDPMPPSDE создаёт сэмплер DPM++ SDE (стохастическое дифференциальное уравнение) для использования в процессе сэмплирования.

Копировать страницуКопировать страницу

## Обзор

SamplerDPMPP_SDE создаёт сэмплер DPM++ SDE (стохастическое дифференциальное уравнение) для использования в процессе сэмплирования. Этот сэмплер предоставляет стохастический метод сэмплирования с настраиваемыми параметрами шума и выбором устройства. Он возвращает объект сэмплера, который можно использовать в конвейере сэмплирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`eta`| Управляет стохастичностью процесса сэмплирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 100.0  
`s_noise`| Управляет количеством шума, добавляемого во время сэмплирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 100.0  
`r`| Параметр, влияющий на поведение сэмплирования (по умолчанию: 0.5)| FLOAT| Да| 0.0 - 100.0  
`устройство_шума`| Выбирает устройство, на котором выполняются вычисления шума. Если установлено значение “cpu”, создаётся сэмплер `dpmpp_sde`; если установлено значение “gpu”, создаётся сэмплер `dpmpp_sde_gpu` (по умолчанию: “gpu”)| COMBO| Да| ”gpu"  
"cpu”  
  
Примечание: Все входы отмечены как расширенные параметры. Выбор `noise_device` определяет, какой вариант сэмплера будет создан: “cpu” соответствует `dpmpp_sde`, а “gpu” — `dpmpp_sde_gpu`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sampler`| Возвращает настроенный объект сэмплера DPM++ SDE для использования в конвейерах сэмплирования| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerDPMPP_SDE/ru.md)

* * *

**Source fingerprint (SHA-256):** `56949712f245abfcc48c09d7d14a1a7778e80ba58535e538484c382d7e0d02c6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerDPMPP_SDE.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerDPMPP_SDE)

[Сэмплер DPMPP_3M_SDE](https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_3M_SDE)[SamplerER_SDE](https://docs.comfy.org/ru/built-in-nodes/SamplerER_SDE)
