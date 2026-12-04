---
url: https://docs.comfy.org/ru/built-in-nodes/VAEDecodeHunyuan3D/
title: \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 Hunyuan 3D VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.189703+00:00
---

# Декодирование Hunyuan 3D VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VAEDecodeHunyuan3D/

Hunyuan 3d

# Декодирование Hunyuan 3D VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VAEDecodeHunyuan3D преобразует латентные представления в 3D-данные вокселей с помощью декодера VAE.

Копировать страницуКопировать страницу

Узел VAEDecodeHunyuan3D преобразует латентные представления в 3D-данные вокселей с помощью декодера VAE. Он обрабатывает латентные сэмплы через модель VAE с настраиваемыми параметрами разбиения на чанки и разрешения для создания объемных данных, подходящих для 3D-приложений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`образцы`| Латентное представление, которое должно быть декодировано в 3D-данные вокселей| LATENT| Да| -  
`vae`| Модель VAE, используемая для декодирования латентных сэмплов| VAE| Да| -  
`количество_частей`| Количество чанков, на которые разбивается обработка для управления памятью. Дополнительный параметр (по умолчанию: 8000)| INT| Да| 1000-500000  
`разрешение_октодерева`| Разрешение структуры октодерева, используемой для генерации 3D-вокселей. Дополнительный параметр (по умолчанию: 256)| INT| Да| 16-512  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voxels`| Сгенерированные 3D-данные вокселей из декодированного латентного представления| VOXEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAEDecodeHunyuan3D/ru.md)

* * *

**Source fingerprint (SHA-256):** `740e328e9e7817aa1a029c5fadddf5457c91bbb5ac12c7e8af2cd81bee6184a7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VAEDecodeHunyuan3D.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VAEDecodeHunyuan3D)

[Пустой латент Hunyuan 3D v2](https://docs.comfy.org/ru/built-in-nodes/EmptyLatentHunyuan3Dv2)[Пустой латент изображения Hunyuan](https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanImageLatent)
