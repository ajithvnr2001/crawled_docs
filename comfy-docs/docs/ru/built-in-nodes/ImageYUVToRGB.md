---
url: https://docs.comfy.org/ru/built-in-nodes/ImageYUVToRGB/
title: ImageYUVToRGB - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.860936+00:00
---

# ImageYUVToRGB - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageYUVToRGB/

Color

# ImageYUVToRGB - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageYUVToRGB преобразует изображения из цветового пространства YUV в цветовое пространство RGB.

Копировать страницуКопировать страницу

Узел ImageYUVToRGB преобразует изображения из цветового пространства YUV в цветовое пространство RGB. Он принимает три отдельных входных изображения, представляющих компоненты Y (яркость), U (синяя проекция) и V (красная проекция), и объединяет их в одно RGB-изображение.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`Y`| Входное изображение компонента Y (яркость). Если изображение имеет более трёх каналов, используются только первые три, которые усредняются в один канал.| IMAGE| Да| -  
`U`| Входное изображение компонента U (синяя проекция). Если изображение имеет более трёх каналов, используются только первые три, которые усредняются в один канал.| IMAGE| Да| -  
`V`| Входное изображение компонента V (красная проекция). Если изображение имеет более трёх каналов, используются только первые три, которые усредняются в один канал.| IMAGE| Да| -  
  
**Примечание:** Все три входных изображения (Y, U и V) должны быть предоставлены вместе и иметь совместимые размеры (совпадающие высота, ширина и размер пакета), чтобы преобразование успешно выполнилось.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Преобразованное RGB-изображение| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageYUVToRGB/ru.md)

* * *

**Source fingerprint (SHA-256):** `47e90b1a9aeb5ddfccea4493021b83e06faad3f84d40c8b0f2b3cec59b192c2e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageYUVToRGB.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageYUVToRGB)

[Преобразовать SDR в HDR](https://docs.comfy.org/ru/built-in-nodes/ImageSDRToHDR)[Нормализовать изображения](https://docs.comfy.org/ru/built-in-nodes/NormalizeImages)
