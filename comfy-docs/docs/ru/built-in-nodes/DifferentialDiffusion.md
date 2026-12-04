---
url: https://docs.comfy.org/ru/built-in-nodes/DifferentialDiffusion/
title: \u0414\u0438\u0444\u0444\u0435\u0440\u0435\u043d\u0446\u0438\u0430\u043b\u044c\u043d\u0430\u044f \u0434\u0438\u0444\u0444\u0443\u0437\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.773040+00:00
---

# Дифференциальная диффузия - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DifferentialDiffusion/

Experimental

# Дифференциальная диффузия - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Differential Diffusion изменяет процесс шумоподавления, применяя бинарную маску на основе пороговых значений временных шагов.

Копировать страницуКопировать страницу

Узел Differential Diffusion изменяет процесс шумоподавления, применяя бинарную маску на основе пороговых значений временных шагов. Он создает маску, которая смешивает исходную маску шумоподавления с бинарной маской на основе порога, что позволяет контролируемо регулировать силу процесса диффузии.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель диффузии для модификации| MODEL| Да| -  
`интенсивность`| Управляет силой смешивания между исходной маской шумоподавления и бинарной пороговой маской (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 1.0  
  
## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`модель`| Модифицированная модель диффузии с обновленной функцией маски шумоподавления| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DifferentialDiffusion/ru.md)

* * *

**Source fingerprint (SHA-256):** `3b1727baa6c546516f5dfb53e6e39f27fc7429cde2ac7fd7dfbab99eebb39816`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DifferentialDiffusion.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DifferentialDiffusion)

[StableCascade_Суперразрешение Controlnet](https://docs.comfy.org/ru/built-in-nodes/StableCascade_SuperResolutionControlnet)[Flux KV Cache](https://docs.comfy.org/ru/built-in-nodes/FluxKVCache)
