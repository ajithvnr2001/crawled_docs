---
url: https://docs.comfy.org/ru/built-in-nodes/HunyuanRefinerLatent/
title: HunyuanRefinerLatent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:27.019236+00:00
---

# HunyuanRefinerLatent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HunyuanRefinerLatent/

Hunyuan Video

# HunyuanRefinerLatent - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел HunyuanRefinerLatent подготавливает данные conditioning и латента для процесса уточнения видео Hunyuan.

Копировать страницуКопировать страницу

Узел HunyuanRefinerLatent подготавливает данные conditioning и латента для процесса уточнения видео Hunyuan. Он присоединяет входные данные латентного изображения к положительному и отрицательному conditioning, применяет к ним значение шумовой аугментации и создает новый латент, заполненный нулями, с 32 каналами для дальнейшей обработки.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`позитив`| Входное положительное кондиционирование для обработки| CONDITIONING| Да| -  
`негатив`| Входное отрицательное кондиционирование для обработки| CONDITIONING| Да| -  
`латент`| Входное латентное представление, используемое в качестве данных латентного изображения для conditioning и для определения размеров выходного латента| LATENT| Да| -  
`шумовое_усиление`| Величина шумовой аугментации, которую нужно применить (по умолчанию: 0.10). Этот параметр отображается в расширенном разделе узла.| FLOAT| Да| 0.0 - 1.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`позитив`| Обработанное положительное кондиционирование с присоединенными данными латентного изображения и примененной шумовой аугментацией| CONDITIONING  
`негатив`| Обработанное отрицательное кондиционирование с присоединенными данными латентного изображения и примененной шумовой аугментацией| CONDITIONING  
`латент`| Новый латент, заполненный нулями, с тем же размером пакета (batch size) и теми же последними тремя размерностями, что и входной латент, и 32 каналами| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HunyuanRefinerLatent/ru.md)

* * *

**Source fingerprint (SHA-256):** `4c5669cf2ad5ba00e176876741b7d8d3f092cc58d2163871a10fd769ee4ff84c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HunyuanRefinerLatent.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HunyuanRefinerLatent)

[HunyuanImageToVideo](https://docs.comfy.org/ru/built-in-nodes/HunyuanImageToVideo)[HunyuanVideo15ImageToVideo](https://docs.comfy.org/ru/built-in-nodes/HunyuanVideo15ImageToVideo)
