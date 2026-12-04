---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanVideo15Latent/
title: \u041f\u0443\u0441\u0442\u043e\u0439 \u043b\u0430\u0442\u0435\u043d\u0442 Hunyuan Video 1.5 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.475118+00:00
---

# Пустой латент Hunyuan Video 1.5 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanVideo15Latent/

Hunyuan Video

# Пустой латент Hunyuan Video 1.5 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт пустой латентный тензор, специально отформатированный для использования с моделью HunyuanVideo 1.5.

Копировать страницуКопировать страницу

Этот узел создаёт пустой латентный тензор, специально отформатированный для использования с моделью HunyuanVideo 1.5. Он создаёт пустую начальную точку для генерации видео, выделяя тензор нулей с правильным количеством каналов и пространственными размерами для латентного пространства модели.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина видеокадра в пикселях.| INT| Да| -  
`высота`| Высота видеокадра в пикселях.| INT| Да| -  
`длина`| Количество кадров в видеопоследовательности.| INT| Да| -  
`размер_пакета`| Количество видеообразцов для генерации в пакете (по умолчанию: 1).| INT| Нет| -  
  
**Примечание:** Пространственные размеры создаваемого латентного тензора вычисляются делением входных `width` и `height` на 16 (этот узел использует коэффициент пространственного масштабирования 16, а не 8). Временная размерность (кадры) вычисляется как `((length - 1) // 4) + 1`. Эти вычисления используют целочисленное деление, поэтому `width` и `height` должны быть кратны 16, чтобы избежать усечения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`samples`| Пустой латентный тензор с размерами, подходящими для модели HunyuanVideo 1.5. Тензор имеет форму `[batch_size, 32, ((length - 1) // 4) + 1, height // 16, width // 16]`. Выход также включает значение `downscale_ratio_spacial`, равное 16.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyHunyuanVideo15Latent/ru.md)

* * *

**Source fingerprint (SHA-256):** `ce7ec75e8433c778d175a3e2ea260a4397aa5507428908b9a32f50fbe9e184c6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyHunyuanVideo15Latent.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyHunyuanVideo15Latent)

[Пустой латент Hunyuan Video 1.0](https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanLatentVideo)[Масштабирование латента Hunyuan Video 1.5 с моделью](https://docs.comfy.org/ru/built-in-nodes/HunyuanVideo15LatentUpscaleWithModel)
