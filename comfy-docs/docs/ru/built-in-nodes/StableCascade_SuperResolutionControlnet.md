---
url: https://docs.comfy.org/ru/built-in-nodes/StableCascade_SuperResolutionControlnet/
title: StableCascade_\u0421\u0443\u043f\u0435\u0440\u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u0435 Controlnet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:09.112385+00:00
---

# StableCascade_Суперразрешение Controlnet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StableCascade_SuperResolutionControlnet/

Stable Cascade

# StableCascade_Суперразрешение Controlnet - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел входит в экспериментальную группу Stable Cascade.

Копировать страницуКопировать страницу

Этот узел входит в экспериментальную группу Stable Cascade. Он подготавливает входные данные для обработки сверхвысокого разрешения (super-resolution) Stable Cascade, кодируя входное изображение с помощью VAE для создания входных данных controlnet и генерируя пустые (заполненные нулями) латентные заполнители для stage C и stage B конвейера Stable Cascade.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение, обрабатываемое для сверхвысокого разрешения. Для кодирования используются только первые 3 цветовых канала (RGB) изображения.| IMAGE| Да| -  
`vae`| Модель VAE, используемая для кодирования входного изображения| VAE| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`controlnet_input`| Представление изображения, закодированное с помощью VAE, подходящее для входных данных controlnet| IMAGE  
`stage_c`| Пустое (заполненное нулями) латентное представление-заполнитель для stage C обработки Stable Cascade, с 16 каналами и размерами, основанными на размере входного изображения, делённом на 16| LATENT  
`stage_b`| Пустое (заполненное нулями) латентное представление-заполнитель для stage B обработки Stable Cascade, с 4 каналами и размерами, основанными на размере входного изображения, делённом на 2| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StableCascade_SuperResolutionControlnet/ru.md)

* * *

**Source fingerprint (SHA-256):** `d9eff373ac7736f2e2f9788d1b43c04bb3212422aa1703d1d58ac512ce476925`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StableCascade_SuperResolutionControlnet.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StableCascade_SuperResolutionControlnet)

[Умножение временного внимания UNet](https://docs.comfy.org/ru/built-in-nodes/UNetTemporalAttentionMultiply)[Дифференциальная диффузия](https://docs.comfy.org/ru/built-in-nodes/DifferentialDiffusion)
