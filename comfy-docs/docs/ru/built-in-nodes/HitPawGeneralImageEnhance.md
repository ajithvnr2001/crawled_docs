---
url: https://docs.comfy.org/ru/built-in-nodes/HitPawGeneralImageEnhance/
title: HitPaw General Image Enhance - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:26.735800+00:00
---

# HitPaw General Image Enhance - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HitPawGeneralImageEnhance/

Hitpaw

# HitPaw General Image Enhance - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел улучшает изображения низкого разрешения, увеличивая их до сверхвысокого разрешения, одновременно удаляя артефакты и шум.

Копировать страницуКопировать страницу

Этот узел улучшает изображения низкого разрешения, увеличивая их до сверхвысокого разрешения, одновременно удаляя артефакты и шум. Он отправляет изображение во внешний API для обработки и может автоматически корректировать размер входных данных, чтобы оставаться в пределах допустимого лимита выходных данных. Максимально допустимый размер выходных данных — 32 мегапикселя.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель улучшения, которую нужно использовать. Модель `generative_portrait` оптимизирована для портретов, а `generative` — универсальная модель.| COMBO| Да| `"generative_portrait"`  
`"generative"`  
`изображение`| Входное изображение для улучшения.| IMAGE| Да| -  
`коэффициент_масштабирования`| Коэффициент, во сколько раз нужно увеличить размеры изображения. Коэффициент 1 означает отсутствие увеличения, 2 удваивает размеры, а 4 увеличивает их в четыре раза.| COMBO| Да| `1`  
`2`  
`4`  
`авто_понижение_разрешения`| Автоматически уменьшать входное изображение, если выходные данные превысят лимит. (по умолчанию: `False`)| BOOLEAN| Нет| -  
  
**Примечание:** Узел выдаёт ошибку, если рассчитанный размер выходных данных (ширина входного изображения × upscale_factor × высота входного изображения × upscale_factor) превышает 32 000 000 пикселей (32MP) и `auto_downscale` отключён. Когда `auto_downscale` включён, узел автоматически уменьшает размер входного изображения или коэффициент увеличения (или и то, и другое), чтобы выходные данные укладывались в лимит 32MP. Выбранные `model` и `upscale_factor` объединяются в имя модели, отправляемое в сервис.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Улучшенное и увеличенное выходное изображение.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HitPawGeneralImageEnhance/ru.md)

* * *

**Source fingerprint (SHA-256):** `eb9adc1ac94c5fb943e3dd8f6617b21c5d3203f0d9ddb93ba1c9d4b4e63bd421`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HitPawGeneralImageEnhance.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HitPawGeneralImageEnhance)

[Grok Image](https://docs.comfy.org/ru/built-in-nodes/GrokImageNode)[Редактирование Ideogram](https://docs.comfy.org/ru/built-in-nodes/IdeogramEditApi)
