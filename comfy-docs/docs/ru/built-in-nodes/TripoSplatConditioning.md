---
url: https://docs.comfy.org/ru/built-in-nodes/TripoSplatConditioning/
title: TripoSplat \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:15.713171+00:00
---

# TripoSplat кондиционирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoSplatConditioning/

Triposplat

# TripoSplat кондиционирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел кодирует входное изображение с помощью кодировщика изображений DINOv3 и Flux2 VAE

Копировать страницуКопировать страницу

Этот узел кодирует входное изображение с помощью кодировщика изображений DINOv3 и Flux2 VAE, чтобы создать положительные и отрицательные данные кондиционирования для модели TripoSplat. Он также создаёт шумовую цель фиксированного размера (латент + данные камеры), которая служит начальной точкой для KSampler.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip_vision`| Кодировщик изображений DINOv3 ViT-H/16+| CLIP_VISION| Да| -  
`vae`| Flux2 VAE| VAE| Да| -  
`изображение`| Входное изображение для кодирования| IMAGE| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Положительные данные кондиционирования, содержащие последовательность признаков DINOv3 и латент Flux2 VAE, передаваемый как эталонный латент| CONDITIONING  
`negative`| Отрицательные данные кондиционирования, содержащие заполненные нулями признаки DINOv3 и заполненный нулями эталонный латент Flux2 VAE| CONDITIONING  
`latent`| Шумовая цель фиксированного размера (латент + камера) для KSampler. Латент представляет собой последовательность shape-code постоянной формы (8192 x 16) в паре с одним токеном камеры (1 x 5)| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoSplatConditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `59ebeef272d125a2cc2045f4ff54f99268b1273d0a1fd46f7462e6d312f3a805`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoSplatConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoSplatConditioning)

[Этап апсемплинга Trellis2](https://docs.comfy.org/ru/built-in-nodes/Trellis2UpsampleStage)[TripoSplat Предобработка Изображения](https://docs.comfy.org/ru/built-in-nodes/TripoSplatPreprocessImage)
