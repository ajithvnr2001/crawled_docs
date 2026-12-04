---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyLTXVLatentVideo/
title: \u041f\u0443\u0441\u0442\u043e\u0435 \u043b\u0430\u0442\u0435\u043d\u0442\u043d\u043e\u0435 \u0432\u0438\u0434\u0435\u043e LTXV - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.789951+00:00
---

# Пустое латентное видео LTXV - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyLTXVLatentVideo/

Ltxv

# Пустое латентное видео LTXV - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел EmptyLTXVLatentVideo создаёт пустой (заполненный нулями) латентный тензор видео, используя указанные вами ширину, высоту, длину и размер пакета.

Копировать страницуКопировать страницу

Узел EmptyLTXVLatentVideo создаёт пустой (заполненный нулями) латентный тензор видео, используя указанные вами ширину, высоту, длину и размер пакета. Он даёт пустую начальную точку для рабочих процессов генерации видео LTXV, при этом размеры латента автоматически сжимаются относительно запрошенного размера видео.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина латентного тензора видео (по умолчанию: 768, шаг: 32)| INT| Да| от 64 до MAX_RESOLUTION  
`высота`| Высота латентного тензора видео (по умолчанию: 512, шаг: 32)| INT| Да| от 64 до MAX_RESOLUTION  
`длина`| Количество кадров в латентном видео (по умолчанию: 97, шаг: 8)| INT| Да| от 1 до MAX_RESOLUTION  
`размер_пакета`| Количество латентных видео, генерируемых в одном пакете (по умолчанию: 1)| INT| Да| от 1 до 4096  
  
Примечание: Латентное видео сжимается по сравнению с запрошенными размерами: пространственные размерности (ширина и высота) делятся на 32, а количество кадров (длина) делится на 8 и округляется вверх до ближайшего целого числа. Значения шага для ширины, высоты и длины помогают сохранять эти деления целочисленными.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`samples`| Сгенерированный пустой латентный тензор с нулевыми значениями в указанных размерностях вместе с пространственным коэффициентом понижения масштаба, равным 32| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyLTXVLatentVideo/ru.md)

* * *

**Source fingerprint (SHA-256):** `0b1e57baf9730d852b03b6bccbb8a033e2be9b9cd2420a0aa3638c31f6d3cd26`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyLTXVLatentVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyLTXVLatentVideo)

[Масштабирование латента Hunyuan Video 1.5 с моделью](https://docs.comfy.org/ru/built-in-nodes/HunyuanVideo15LatentUpscaleWithModel)[LTXV Декодирование аудио VAE](https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAEDecode)
