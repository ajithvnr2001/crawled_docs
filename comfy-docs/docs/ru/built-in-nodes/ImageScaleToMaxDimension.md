---
url: https://docs.comfy.org/ru/built-in-nodes/ImageScaleToMaxDimension/
title: \u041c\u0430\u0441\u0448\u0442\u0430\u0431\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0434\u043e \u043c\u0430\u043a\u0441\u0438\u043c\u0430\u043b\u044c\u043d\u043e\u0433\u043e \u0440\u0430\u0437\u043c\u0435\u0440\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:26.090429+00:00
---

# Масштабирование до максимального размера - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageScaleToMaxDimension/

Upscaling

# Масштабирование до максимального размера - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageScaleToMaxDimension изменяет размер изображений, чтобы они помещались в заданный максимальный размер, сохраняя исходное соотношение сторон.

Копировать страницуКопировать страницу

Узел ImageScaleToMaxDimension изменяет размер изображений, чтобы они помещались в заданный максимальный размер, сохраняя исходное соотношение сторон. Он определяет, является ли изображение портретным или альбомным, затем масштабирует большую сторону до целевого размера, пропорционально изменяя меньшую сторону. Узел поддерживает несколько методов масштабирования для различных требований к качеству и производительности.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для масштабирования| IMAGE| Да| -  
`метод увеличения`| Метод интерполяции, используемый для масштабирования изображения (по умолчанию: “area”)| STRING| Да| ”area"  
"lanczos"  
"bilinear"  
"nearest-exact"  
"bilinear"  
"bicubic"  
"ravu”  
`максимальный размер`| Максимальный размер масштабированного изображения (по умолчанию: 512)| INT| Да| от 0 до 16384  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Масштабированное изображение, наибольшая сторона которого соответствует заданному размеру| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageScaleToMaxDimension/ru.md)

* * *

**Source fingerprint (SHA-256):** `ce90c5107466927cb0e17c16e37e47ef939273253497acd4a23c4a73608e4f22`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageScaleToMaxDimension.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageScaleToMaxDimension)

[Масштабировать изображение на](https://docs.comfy.org/ru/built-in-nodes/ImageScaleBy)[Масштабировать изображение до общего количества пикселей](https://docs.comfy.org/ru/built-in-nodes/ImageScaleToTotalPixels)
