---
url: https://docs.comfy.org/ru/built-in-nodes/StableCascade_StageC_VAEEncode/
title: \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 VAE \u044d\u0442\u0430\u043f\u0430 C Stable Cascade - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:08.950290+00:00
---

# Кодирование VAE этапа C Stable Cascade - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StableCascade_StageC_VAEEncode/

Stable Cascade

# Кодирование VAE этапа C Stable Cascade - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел StableCascadeStageCVAEEncode обрабатывает входное изображение через VAE-энкодер для создания латентных представлений для модели Stable Cascade.

Копировать страницуКопировать страницу

Узел StableCascade_StageC_VAEEncode обрабатывает входное изображение через VAE-энкодер для создания латентных представлений для модели Stable Cascade. Сначала он изменяет размер изображения на основе коэффициента сжатия и коэффициента уменьшения VAE, затем кодирует изменённое изображение. Узел выводит два латентных тензора: один для стадии C (фактический результат кодирования) и один для стадии B (заполнитель из нулей).

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение, которое будет закодировано в латентное пространство| IMAGE| Да| -  
`vae`| Модель VAE, используемая для кодирования изображения| VAE| Да| -  
`сжатие`| Коэффициент сжатия, применяемый к изображению перед кодированием. Размеры изображения делятся на это значение, затем умножаются на коэффициент уменьшения VAE. Это расширенный параметр. (по умолчанию: 42)| INT| Да| 4-128  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`этап_c`| Закодированное латентное представление для стадии C модели Stable Cascade| LATENT  
`этап_b`| Заполнитель латентного представления для стадии B. В настоящее время возвращает тензор, заполненный нулями, с размерами, вычисленными из размера входного изображения.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StableCascade_StageC_VAEEncode/ru.md)

* * *

**Source fingerprint (SHA-256):** `1679aaac77057fcc359e5428906d5227f6c2dde721aabbfb5a32c08738ac376c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StableCascade_StageC_VAEEncode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StableCascade_StageC_VAEEncode)

[Пустое латентное изображение Stable Cascade](https://docs.comfy.org/ru/built-in-nodes/StableCascade_EmptyLatentImage)[Пустой SD3LatentImage](https://docs.comfy.org/ru/built-in-nodes/EmptySD3LatentImage)
