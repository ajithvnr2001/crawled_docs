---
url: https://docs.comfy.org/ru/built-in-nodes/SeedVR2Preprocess/
title: \u041f\u0440\u0435\u0434\u043e\u0431\u0440\u0430\u0431\u043e\u0442\u043a\u0430 \u0432\u0445\u043e\u0434\u043d\u044b\u0445 \u0434\u0430\u043d\u043d\u044b\u0445 SeedVR2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:05.017567+00:00
---

# Предобработка входных данных SeedVR2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SeedVR2Preprocess/

Pre Processors

# Предобработка входных данных SeedVR2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел подготавливает изображение или видео с изменённым размером для модели SeedVR2, дополняя его до формы, которую ожидает модель.

Копировать страницуКопировать страницу

Этот узел подготавливает изображение или видео с изменённым размером для модели SeedVR2, дополняя его до формы, которую ожидает модель. Значения пикселей ограничиваются диапазоном 0–1, высота и ширина дополняются до кратных 16, а количество кадров дополняется повторением последнего кадра, пока не будет соответствовать шаблону 4n+1 (1, 5, 9, 13, …). Альфа-канал отбрасывается во время обработки; сопутствующий узел Post-Process SeedVR2 Output позже восстанавливает его из исходного изображения с изменённым размером.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`resized_images`| Изображение с изменённым размером для обработки.| IMAGE| Да| -  
  
Примечание: Входные данные могут быть одним кадром, последовательностью кадров или пакетом видео (4-D или 5-D тензоры IMAGE). Если у них больше 3 каналов, альфа-канал отбрасывается и сохраняется только RGB. Меньшая сторона входных данных должна быть не менее 2 пикселей. Пространственное дополнение заполняется чёрным (значение 0), а допустимое количество кадров соответствует шаблону 4n+1 (1, 5, 9, 13, …).

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`images`| Дополненное изображение для кодирования VAE.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeedVR2Preprocess/ru.md)

* * *

**Source fingerprint (SHA-256):** `f4fa433d299feba40696f27ff365c59988e5102112f09536724b5db5b09416bb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SeedVR2Preprocess.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SeedVR2Preprocess)

[Постобработка вывода SeedVR2](https://docs.comfy.org/ru/built-in-nodes/SeedVR2PostProcessing)[GLSL Shader](https://docs.comfy.org/ru/built-in-nodes/GLSLShader)
