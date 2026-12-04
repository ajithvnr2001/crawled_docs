---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_2M_SDE/
title: \u0421\u044d\u043c\u043f\u043b\u0435\u0440 DPMPP_2M_SDE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:01.482183+00:00
---

# Сэмплер DPMPP_2M_SDE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_2M_SDE/

Samplers

# Сэмплер DPMPP_2M_SDE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SamplerDPMPP2MSDE создаёт сэмплер DPM++ 2M SDE для диффузионных моделей.

Копировать страницуКопировать страницу

Узел SamplerDPMPP_2M_SDE создаёт сэмплер DPM++ 2M SDE для диффузионных моделей. Этот сэмплер использует решатели дифференциальных уравнений второго порядка со стохастическими дифференциальными уравнениями для генерации образцов. Он предоставляет различные типы решателей и параметры обработки шума для управления процессом сэмплирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`тип_решателя`| Тип решателя дифференциальных уравнений, используемый в процессе сэмплирования (по умолчанию: “midpoint”)| COMBO| Да| `"midpoint"`  
`"heun"`  
`eta`| Управляет стохастичностью процесса сэмплирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 100.0  
`s_noise`| Управляет количеством шума, добавляемого во время сэмплирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 100.0  
`устройство_шума`| Устройство, на котором выполняются расчёты шума. Если задано значение “cpu”, сэмплер использует генерацию шума на базе CPU; если задано “gpu”, используется генерация шума на базе GPU, что потенциально повышает производительность (по умолчанию: “gpu”)| COMBO| Да| `"gpu"`  
`"cpu"`  
  
Примечание: `eta`, `s_noise` и `noise_device` помечены как расширенные параметры и отображаются в расширенном разделе интерфейса узла.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sampler`| Настроенный объект сэмплера, готовый к использованию в конвейере сэмплирования| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerDPMPP_2M_SDE/ru.md)

* * *

**Source fingerprint (SHA-256):** `42f5f098fa7573ca8a1a6085b72675ee6cb0ae8e7865c5793a815a6ef2495f82`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerDPMPP_2M_SDE.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerDPMPP_2M_SDE)

[Адаптивный сэмплер DPM](https://docs.comfy.org/ru/built-in-nodes/SamplerDPMAdaptative)[Сэмплер DPMPP_2S_Ancestral](https://docs.comfy.org/ru/built-in-nodes/SamplerDPMPP_2S_Ancestral)
