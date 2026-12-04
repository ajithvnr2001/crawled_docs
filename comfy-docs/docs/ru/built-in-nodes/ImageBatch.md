---
url: https://docs.comfy.org/ru/built-in-nodes/ImageBatch/
title: \u041f\u0430\u0440\u0442\u0438\u044f \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:28.046747+00:00
---

# Партия изображений - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageBatch/

изображение

# Партия изображений - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageBatch предназначен для объединения двух изображений в один пакет.

Копировать страницуКопировать страницу

Узел `ImageBatch` предназначен для объединения двух изображений в один пакет. Если размеры изображений не совпадают, он автоматически масштабирует второе изображение до размеров первого перед их объединением.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`изображение1`| Первое изображение, объединяемое в пакет. Служит эталоном для размеров, к которым будет приведено второе изображение при необходимости.| `IMAGE`  
`изображение2`| Второе изображение, объединяемое в пакет. Автоматически масштабируется до размеров первого изображения, если они различаются.| `IMAGE`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`image`| Объединённый пакет изображений, где второе изображение при необходимости масштабировано до размеров первого.| `IMAGE`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageBatch/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageBatch.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageBatch)

[Получить размер изображения](https://docs.comfy.org/ru/built-in-nodes/GetImageSize)[Сравнение изображений](https://docs.comfy.org/ru/built-in-nodes/ImageCompare)
