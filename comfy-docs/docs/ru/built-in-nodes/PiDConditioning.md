---
url: https://docs.comfy.org/ru/built-in-nodes/PiDConditioning/
title: PiD Conditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.668587+00:00
---

# PiD Conditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PiDConditioning/

Conditioning

# PiD Conditioning - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Прикрепляет латент и значение degradesigma к CONDITIONING, чтобы их можно было использовать для декодирования PiD или апскейлинга.

Копировать страницуКопировать страницу

Прикрепляет латент и значение `degrade_sigma` к CONDITIONING, чтобы их можно было использовать для декодирования PiD или апскейлинга. Это позволяет управлять степенью деградации латента перед его обработкой.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`positive`| Данные CONDITIONING, к которым нужно прикрепить латент и sigma деградации.| CONDITIONING| Да| -  
`latent`| Латент (из VAEEncode или KSampler), который нужно прикрепить к CONDITIONING.| LATENT| Да| -  
`latent_format`| Формат латента. Латенты Flux1 (16 каналов) и Flux2 (128 каналов) автоматически определяются по размерности каналов при значении “flux”. Для SD3 (16 каналов), SDXL (4 канала) или QwenImage (16 каналов) выберите вручную (по умолчанию: “flux”).| COMBO| Да| `"flux"`  
`"sd3"`  
`"sdxl"`  
`"qwenimage"`  
`degrade_sigma`| Величина применяемой деградации. 0 означает чистый латент. Увеличьте это значение, чтобы очистить от шума повреждённые выходные латенты (по умолчанию: 0.0).| FLOAT| Да| 0.0 до 1.0 (шаг: 0.01)  
  
Примечание. Когда для `latent_format` задано значение `"flux"`, узел автоматически определяет тип латента по размерности каналов: 128 каналов рассматриваются как латенты Flux2, а 16 каналов — как латенты Flux1. Примечание. Неподдерживаемое значение `latent_format` вызывает ошибку, но все доступные варианты обрабатываются узлом.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Исходные данные CONDITIONING с прикреплённым латентом и значением sigma деградации.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PiDConditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `24f613b33e7872cb35f458aa5794a3cc4d37ceaecd43725039edef75f4a512bc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PiDConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PiDConditioning)

[NormalizeVideoLatentStart](https://docs.comfy.org/ru/built-in-nodes/NormalizeVideoLatentStart)[Эталонный латент](https://docs.comfy.org/ru/built-in-nodes/ReferenceLatent)
