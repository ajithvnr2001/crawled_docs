---
url: https://docs.comfy.org/ru/built-in-nodes/ImageScaleToTotalPixels/
title: \u041c\u0430\u0441\u0448\u0442\u0430\u0431\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0434\u043e \u043e\u0431\u0449\u0435\u0433\u043e \u043a\u043e\u043b\u0438\u0447\u0435\u0441\u0442\u0432\u0430 \u043f\u0438\u043a\u0441\u0435\u043b\u0435\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.537728+00:00
---

# Масштабировать изображение до общего количества пикселей - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageScaleToTotalPixels/

Upscaling

# Масштабировать изображение до общего количества пикселей - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageScaleToTotalPixels предназначен для изменения размера изображений до указанного общего количества пикселей с сохранением соотношения сторон.

Копировать страницуКопировать страницу

Узел ImageScaleToTotalPixels предназначен для изменения размера изображений до указанного общего количества пикселей с сохранением соотношения сторон. Он предоставляет различные методы для апскейла изображения для достижения желаемого количества пикселей.

## Входы

Параметр| Описание| Тип данных  
---|---|---  
`изображение`| Входное изображение, которое будет увеличено до указанного общего количества пикселей.| `IMAGE`  
`метод_апскейла`| Метод, используемый для увеличения изображения. Влияет на качество и характеристики увеличенного изображения.| COMBO[STRING]  
`мегапиксели`| Целевой размер изображения в мегапикселях. Определяет общее количество пикселей в увеличенном изображении.| `FLOAT`  
  
## Выходы

Параметр| Описание| Тип данных  
---|---|---  
`изображение`| Увеличенное изображение с указанным общим количеством пикселей, сохраняющее исходное соотношение сторон.| `IMAGE`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageScaleToTotalPixels/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageScaleToTotalPixels.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageScaleToTotalPixels)

[Масштабирование до максимального размера](https://docs.comfy.org/ru/built-in-nodes/ImageScaleToMaxDimension)[Апскейл изображения (с использованием модели)](https://docs.comfy.org/ru/built-in-nodes/ImageUpscaleWithModel)
