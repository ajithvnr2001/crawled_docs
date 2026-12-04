---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyMochiLatentVideo/
title: \u041f\u0443\u0441\u0442\u043e\u0439 MochiLatentVideo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.964898+00:00
---

# Пустой MochiLatentVideo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyMochiLatentVideo/

Mochi

# Пустой MochiLatentVideo - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

EmptyMochiLatentVideo создаёт пустой латентный тензор видео с размерами, которые вы задаёте.

Копировать страницуКопировать страницу

EmptyMochiLatentVideo создаёт пустой латентный тензор видео с размерами, которые вы задаёте. Он генерирует заполненное нулями латентное представление, которое можно использовать в качестве отправной точки для рабочих процессов генерации видео. Узел позволяет задать ширину, высоту, длину и размер пакета латентного тензора видео.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина латентного видео в пикселях (по умолчанию: 848, значения увеличиваются с шагом 16)| INT| Да| от 16 до MAX_RESOLUTION  
`высота`| Высота латентного видео в пикселях (по умолчанию: 480, значения увеличиваются с шагом 16)| INT| Да| от 16 до MAX_RESOLUTION  
`длина`| Количество кадров в латентном видео (по умолчанию: 25, значения увеличиваются с шагом 6, начиная с 7)| INT| Да| от 7 до MAX_RESOLUTION  
`размер_пакета`| Количество латентных видео для генерации в пакете (по умолчанию: 1)| INT| Нет| от 1 до 4096  
  
**Примечание:** Фактические латентные размеры рассчитываются как width/8 и height/8, временное измерение рассчитывается как `((length - 1) // 6) + 1`, а тензор имеет 12 каналов. Поскольку `length` увеличивается с шагом 6, начиная с 7, допустимые значения — 7, 13, 19, 25 и так далее.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`samples`| Пустой латентный тензор видео с указанными размерами, содержащий все нули| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyMochiLatentVideo/ru.md)

* * *

**Source fingerprint (SHA-256):** `1774e1b54b429a946172ba9f609b433d99c0ca2ced2d9e0e3b0b85c82e5141b2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyMochiLatentVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyMochiLatentVideo)

[Пустой latent-аудио MiniMax Music3](https://docs.comfy.org/ru/built-in-nodes/EmptyMiniMaxMusic3LatentAudio)[Пустой Qwen Image Layered latent](https://docs.comfy.org/ru/built-in-nodes/EmptyQwenImageLayeredLatentImage)
