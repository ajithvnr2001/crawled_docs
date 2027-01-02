---
url: https://docs.comfy.org/ru/built-in-nodes/ResizeAndPadImage/
title: \u0418\u0437\u043c\u0435\u043d\u0435\u043d\u0438\u0435 \u0440\u0430\u0437\u043c\u0435\u0440\u0430 \u0438 \u0437\u0430\u043f\u043e\u043b\u043d\u0435\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:25.847169+00:00
---

# Изменение размера и заполнение изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ResizeAndPadImage/

Transform

# Изменение размера и заполнение изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ResizeAndPadImage изменяет размер изображения, чтобы оно поместилось в заданные размеры с сохранением исходного соотношения сторон.

Копировать страницуКопировать страницу

Узел ResizeAndPadImage изменяет размер изображения, чтобы оно поместилось в заданные размеры с сохранением исходного соотношения сторон. Изображение пропорционально уменьшается, чтобы вписаться в целевую ширину и высоту, после чего по краям добавляются поля для заполнения оставшегося пространства. Цвет полей и метод интерполяции можно настроить для управления внешним видом заполненных областей и качеством изменения размера.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для изменения размера и добавления полей| IMAGE| Да| -  
`целевая_ширина`| Желаемая ширина выходного изображения (по умолчанию: 512)| INT| Да| от 1 до MAX_RESOLUTION  
`целевая_высота`| Желаемая высота выходного изображения (по умолчанию: 512)| INT| Да| от 1 до MAX_RESOLUTION  
`цвет_заполнения`| Цвет, используемый для полей вокруг изменённого изображения (по умолчанию: “white”)| COMBO| Да| ”white"  
"black”  
`интерполяция`| Метод интерполяции, используемый при изменении размера изображения (по умолчанию: “area”)| COMBO| Да| ”area"  
"bicubic"  
"nearest-exact"  
"bilinear"  
"lanczos"  
"ravu”  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Выходное изображение после изменения размера и добавления полей| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeAndPadImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `527a7260282f5233478e00fb33812c5a179d46f69db5e3c8546b8c2551dac176`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ResizeAndPadImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ResizeAndPadImage)

[Случайное кадрирование изображений](https://docs.comfy.org/ru/built-in-nodes/RandomCropImages)[Изменить размер изображений по длинной стороне](https://docs.comfy.org/ru/built-in-nodes/ResizeImagesByLongerEdge)
