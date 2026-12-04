---
url: https://docs.comfy.org/ru/built-in-nodes/LumaReferenceNode/
title: LumaReferenceNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:39.014506+00:00
---

# LumaReferenceNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LumaReferenceNode/

Luma

# LumaReferenceNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел хранит изображение и значение веса для использования с узлом Luma Generate Image.

Копировать страницуКопировать страницу

Этот узел хранит изображение и значение веса для использования с узлом Luma Generate Image. Он создает цепочку ссылок, которая может быть передана другим узлам Luma для влияния на генерацию изображения. Узел может либо начать новую цепочку ссылок, либо добавить к существующей.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Изображение, используемое в качестве ссылки.| IMAGE| Да| -  
`weight`| Вес ссылки на изображение (по умолчанию: 1.0).| FLOAT| Да| 0.0 - 1.0  
`luma_ref`| Необязательная существующая цепочка ссылок Luma, к которой нужно добавить.| LUMA_REF| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`luma_ref`| Цепочка ссылок Luma, содержащая изображение и вес.| LUMA_REF  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaReferenceNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `1ad653f0ad7c56702f607ebc3c3d117196295e4e3b044a2c6f1aa3db18869a40`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LumaReferenceNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LumaReferenceNode)

[Luma UNI-1 Image](https://docs.comfy.org/ru/built-in-nodes/LumaImageNode2)[Magnific: Пересвет изображения](https://docs.comfy.org/ru/built-in-nodes/MagnificImageRelightNode)
