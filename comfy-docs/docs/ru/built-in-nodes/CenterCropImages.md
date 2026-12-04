---
url: https://docs.comfy.org/ru/built-in-nodes/CenterCropImages/
title: \u041e\u0431\u0440\u0435\u0437\u043a\u0430 \u043f\u043e \u0446\u0435\u043d\u0442\u0440\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:12.260913+00:00
---

# Обрезка по центру - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CenterCropImages/

Transform

# Обрезка по центру - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Center Crop Images обрезает изображение от его центра до заданной ширины и высоты.

Копировать страницуКопировать страницу

Узел Center Crop Images обрезает изображение от его центра до заданной ширины и высоты. Он вычисляет центральную область входного изображения и извлекает прямоугольную область указанных размеров. Если запрошенный размер обрезки превышает размер изображения, обрезка будет ограничена границами изображения.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Входное изображение для обрезки.| IMAGE| Да| -  
`ширина`| Ширина области обрезки (по умолчанию: 512).| INT| Да| от 1 до 8192  
`высота`| Высота области обрезки (по умолчанию: 512).| INT| Да| от 1 до 8192  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Результирующее изображение после операции обрезки от центра.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CenterCropImages/ru.md)

* * *

**Source fingerprint (SHA-256):** `4361b6630ab1833e035d6ab04a130fb36fff33cddc36b54ff5a2d8e04534a555`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CenterCropImages.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CenterCropImages)

[GLSL Shader](https://docs.comfy.org/ru/built-in-nodes/GLSLShader)[CropByBBoxes](https://docs.comfy.org/ru/built-in-nodes/CropByBBoxes)
