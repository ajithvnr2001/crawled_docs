---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVLatentUpsampler/
title: LTXVLatentUpsampler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:33.651727+00:00
---

# LTXVLatentUpsampler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVLatentUpsampler/

Ltxv

# LTXVLatentUpsampler - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXVLatentUpsampler увеличивает пространственное разрешение латентного представления видео в два раза.

Копировать страницуКопировать страницу

Узел LTXVLatentUpsampler увеличивает пространственное разрешение латентного представления видео в два раза. Он использует специализированную модель увеличения для обработки латентных данных, которые сначала денормализуются, а затем повторно нормализуются с использованием статистики каналов предоставленного VAE. Этот узел предназначен для рабочих процессов с видео в латентном пространстве.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`образцы`| Входное латентное представление видео, которое нужно увеличить.| LATENT| Да|   
`модель увеличения`| Загруженная модель, используемая для двукратного увеличения латентных данных.| LATENT_UPSCALE_MODEL| Да|   
`vae`| Модель VAE, используемая для денормализации входных латентов перед увеличением и для нормализации выходных латентов после него.| VAE| Да|   
  
Примечание: В ComfyUI этот узел помечен как экспериментальный.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Увеличенное латентное представление, пространственные размеры которого вдвое больше, чем у входных данных. Выходной латент имеет тот же размер пакета, число каналов и временную длину, что и входной. `noise_mask` из входных данных, если он присутствует, удаляется из выходных.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVLatentUpsampler/ru.md)

* * *

**Source fingerprint (SHA-256):** `7d7f0b733cb3758e9ec985cac30134d719b130b5b86c35bfdd14576a5b4575db`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVLatentUpsampler.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVLatentUpsampler)

[LTXV Заморозить латент](https://docs.comfy.org/ru/built-in-nodes/LTXVFreezeLatent)[Разделить AV-латент](https://docs.comfy.org/ru/built-in-nodes/LTXVSeparateAVLatent)
