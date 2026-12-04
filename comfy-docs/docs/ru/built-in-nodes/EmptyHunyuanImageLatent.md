---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanImageLatent/
title: \u041f\u0443\u0441\u0442\u043e\u0439 \u043b\u0430\u0442\u0435\u043d\u0442 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f Hunyuan - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.373647+00:00
---

# Пустой латент изображения Hunyuan - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanImageLatent/

Hunyuan Image

# Пустой латент изображения Hunyuan - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел EmptyHunyuanImageLatent создаёт пустое латентное пространство, заполненное нулями, для моделей генерации изображений Hunyuan.

Копировать страницуКопировать страницу

Узел EmptyHunyuanImageLatent создаёт пустое латентное пространство, заполненное нулями, для моделей генерации изображений Hunyuan. Он формирует пустой начальный латент с заданными шириной, высотой и размером пакета, который затем можно передавать в последующие узлы рабочего процесса. Латентный тензор содержит 64 канала, а каждый пространственный размер равен соответствующему размеру в пикселях, делённому на 32.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина генерируемого латентного изображения в пикселях (по умолчанию: 2048, шаг: 32)| INT| Да| от 64 до MAX_RESOLUTION  
`высота`| Высота генерируемого латентного изображения в пикселях (по умолчанию: 2048, шаг: 32)| INT| Да| от 64 до MAX_RESOLUTION  
`размер_пакета`| Количество латентных образцов для генерации в пакете (по умолчанию: 1)| INT| Да| от 1 до 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Пустой латентный тензор с 64 каналами и размерами высота ÷ 32 на ширина ÷ 32, готовый для обработки изображений Hunyuan| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyHunyuanImageLatent/ru.md)

* * *

**Source fingerprint (SHA-256):** `31fc10d43c224810709870cf40256b6fccd4743445ea9d98d148d443bc591d7a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyHunyuanImageLatent.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyHunyuanImageLatent)

[Декодирование Hunyuan 3D VAE](https://docs.comfy.org/ru/built-in-nodes/VAEDecodeHunyuan3D)[Пустой латент Hunyuan Video 1.0](https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanLatentVideo)
