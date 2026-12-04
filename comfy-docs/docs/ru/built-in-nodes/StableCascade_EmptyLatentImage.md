---
url: https://docs.comfy.org/ru/built-in-nodes/StableCascade_EmptyLatentImage/
title: \u041f\u0443\u0441\u0442\u043e\u0435 \u043b\u0430\u0442\u0435\u043d\u0442\u043d\u043e\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 Stable Cascade - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:08.400261+00:00
---

# Пустое латентное изображение Stable Cascade - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StableCascade_EmptyLatentImage/

Stable Cascade

# Пустое латентное изображение Stable Cascade - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел StableCascadeEmptyLatentImage создаёт пустые латентные тензоры для моделей Stable Cascade.

Копировать страницуКопировать страницу

Узел StableCascade_EmptyLatentImage создаёт пустые латентные тензоры для моделей Stable Cascade. Он генерирует два отдельных латентных представления — одно для стадии C, другое для стадии B — с размерами, вычисляемыми на основе входного разрешения и настроек сжатия. Этот узел служит отправной точкой для пайплайна генерации Stable Cascade.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина выходного изображения в пикселях (по умолчанию: 1024, шаг: 8)| INT| Да| от 256 до MAX_RESOLUTION  
`высота`| Высота выходного изображения в пикселях (по умолчанию: 1024, шаг: 8)| INT| Да| от 256 до MAX_RESOLUTION  
`сжатие`| Коэффициент сжатия, определяющий размеры латентного представления для стадии C (по умолчанию: 42, шаг: 1). Это расширенный параметр.| INT| Да| от 4 до 128  
`размер_пакета`| Количество латентных образцов, генерируемых в пакете (по умолчанию: 1)| INT| Да| от 1 до 4096  
  
Примечание. Значение `compression` управляет размером латентного представления стадии C: его высота и ширина равны входным `height` и `width`, разделённым на `compression`. Латентное представление стадии B всегда использует фиксированное сжатие 4.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`stage_c`| Латентный тензор стадии C с размерами [batch_size, 16, height//compression, width//compression]| LATENT  
`stage_b`| Латентный тензор стадии B с размерами [batch_size, 4, height//4, width//4]| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StableCascade_EmptyLatentImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `f336f87d0ec14b3716efda2cfaa194b1f80707d64821bb56ade7d88d9bd5b53f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StableCascade_EmptyLatentImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StableCascade_EmptyLatentImage)

[Объединить SeedVR2 latents](https://docs.comfy.org/ru/built-in-nodes/SeedVR2TemporalMerge)[Кодирование VAE этапа C Stable Cascade](https://docs.comfy.org/ru/built-in-nodes/StableCascade_StageC_VAEEncode)
