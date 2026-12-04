---
url: https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3LatentUpscaleWithModel/
title: Latent-\u0430\u043f\u0441\u043a\u0435\u0439\u043b MiniMax H3 \u0441 \u043c\u043e\u0434\u0435\u043b\u044c\u044e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:42.166435+00:00
---

# Latent-апскейл MiniMax H3 с моделью - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3LatentUpscaleWithModel/

Latent

# Latent-апскейл MiniMax H3 с моделью - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

MiniMax H3 Latent Upscale With Model изменяет размер видеочасти латента MiniMax H3 до целевой ширины и высоты с помощью модели латентного апскейла.

Копировать страницуКопировать страницу

MiniMax H3 Latent Upscale With Model изменяет размер видеочасти латента MiniMax H3 до целевой ширины и высоты с помощью модели латентного апскейла. Аудиолатент передаётся без изменений, поэтому клип сохраняет звук и повторная дискретизация не требуется. Используйте его после сэмплирования MiniMax H3 и перед декодированием H3 VAE, когда клип должен получиться больше.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель латентного апскейла, обычно загружаемая с помощью Load Latent Upscale Model. Должна быть 3D-свёрточной моделью латентного апскейла MiniMax H3.| LATENT_UPSCALE_MODEL| Да| -  
`сэмплы`| Латент MiniMax H3 для изменения размера. Вложенный латент сохраняет свою аудиочасть как есть.| LATENT| Да| -  
`ширина`| Целевая ширина видео в пикселях. Латент изменяется до `width / 16` столбцов, поэтому значение округляется вниз до кратного 16. (по умолчанию: 2560)| INT| Да| 32–16384 (шаг 32)  
`высота`| Целевая высота видео в пикселях, также округляется вниз до кратного 16. (по умолчанию: 1440)| INT| Да| 32–16384 (шаг 32)  
  
Если запрошенный размер уже совпадает с латентом, входной латент возвращается без изменений. У масштабированного латента нет `noise_mask`, поэтому частично маскированный латент теряет свою маску. Сеть выполняет 3D-свёртки временными блоками, благодаря чему использование памяти на длинных клипах остаётся близким к использованию для одного блока.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Латент с изменённым размером, готовый для декодирования H3 VAE.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MiniMaxH3LatentUpscaleWithModel/ru.md)

* * *

**Source fingerprint (SHA-256):** `cd659baace5a21620033dd3470b854cccbada01d09545a2f61273b949c3a004b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MiniMaxH3LatentUpscaleWithModel.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MiniMaxH3LatentUpscaleWithModel)

[Кодировать VAE (плитками)](https://docs.comfy.org/ru/built-in-nodes/VAEEncodeTiled)[Аудиоэнкодер - Загрузчик](https://docs.comfy.org/ru/built-in-nodes/AudioEncoderLoader)
