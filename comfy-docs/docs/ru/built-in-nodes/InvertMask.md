---
url: https://docs.comfy.org/ru/built-in-nodes/InvertMask/
title: \u0418\u043d\u0432\u0435\u0440\u0442\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u043c\u0430\u0441\u043a\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:30.504735+00:00
---

# Инвертировать маску - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/InvertMask/

Mask

# Инвертировать маску - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел InvertMask предназначен для инвертирования значений заданной маски, что позволяет поменять местами замаскированные и незамаскированные области.

Копировать страницуКопировать страницу

Узел InvertMask предназначен для инвертирования значений заданной маски, что позволяет поменять местами замаскированные и незамаскированные области. Эта операция является основополагающей в задачах обработки изображений, когда необходимо переключить фокус внимания между передним и задним планом.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`маска`| Параметр `маска` представляет собой входную маску, подлежащую инвертированию. Он имеет решающее значение для определения областей, которые будут изменены в процессе инверсии.| MASK  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`маска`| На выходе получается инвертированная версия входной маски, где ранее замаскированные области становятся незамаскированными и наоборот.| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/InvertMask/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/InvertMask.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/InvertMask)

[Преобразовать изображение в маску](https://docs.comfy.org/ru/built-in-nodes/ImageToMask)[Составная маска](https://docs.comfy.org/ru/built-in-nodes/MaskComposite)
