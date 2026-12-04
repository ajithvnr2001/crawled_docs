---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerSEEDS2/
title: SamplerSEEDS2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:01.940663+00:00
---

# SamplerSEEDS2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerSEEDS2/

Samplers

# SamplerSEEDS2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предоставляет настраиваемый сэмплер для генерации изображений.

Копировать страницуКопировать страницу

Этот узел предоставляет настраиваемый сэмплер для генерации изображений. Он основан на решателе стохастического дифференциального уравнения (SDE) и может работать как несколько конкретных сэмплеров в зависимости от настроек, включая `seeds_2`, `exp_heun_2_x0` и `exp_heun_2_x0_sde`.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`solver_type`| Выбирает базовый алгоритм решателя для сэмплера.| COMBO| Да| ”phi_1"  
"phi_2”  
`eta`| Сила стохастичности (по умолчанию: 1.0).| FLOAT| Нет| 0.0 - 100.0  
`s_noise`| Множитель шума SDE (по умолчанию: 1.0).| FLOAT| Нет| 0.0 - 100.0  
`r`| Относительный размер шага для промежуточного этапа (узел c2) (по умолчанию: 0.5).| FLOAT| Нет| 0.01 - 1.0  
  
**Примечание:** В описании узла определены следующие пресеты сэмплера:

  * `seeds_2`: настройки по умолчанию
  * `exp_heun_2_x0`: `solver_type` = “phi_2”, `r` = 1.0, `eta` = 0.0
  * `exp_heun_2_x0_sde`: `solver_type` = “phi_2”, `r` = 1.0, `eta` = 1.0, `s_noise` = 1.0



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sampler`| Настроенный объект сэмплера, который можно передать другим узлам сэмплирования.| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerSEEDS2/ru.md)

* * *

**Source fingerprint (SHA-256):** `f48744a706a49ef93d41845bf8c308af971853f6150afd00ded45f0317ffc4f9`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerSEEDS2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerSEEDS2)

[SamplerSASolver](https://docs.comfy.org/ru/built-in-nodes/SamplerSASolver)[VOIDSampler](https://docs.comfy.org/ru/built-in-nodes/VOIDSampler)
