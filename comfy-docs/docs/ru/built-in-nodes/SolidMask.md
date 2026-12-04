---
url: https://docs.comfy.org/ru/built-in-nodes/SolidMask/
title: \u0421\u043f\u043b\u043e\u0448\u043d\u0430\u044f \u043c\u0430\u0441\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:07.447654+00:00
---

# Сплошная маска - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SolidMask/

Mask

# Сплошная маска - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SolidMask генерирует однородную маску с заданным значением по всей своей площади.

Копировать страницуКопировать страницу

Узел SolidMask генерирует однородную маску с заданным значением по всей своей площади. Он предназначен для создания масок определённых размеров и интенсивности, что полезно в различных задачах обработки изображений и работы с масками.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`значение`| Задаёт значение интенсивности маски, влияя на её общий вид и применимость в последующих операциях.| FLOAT  
`ширина`| Определяет ширину создаваемой маски, напрямую влияя на её размер и соотношение сторон.| INT  
`высота`| Задаёт высоту создаваемой маски, влияя на её размер и соотношение сторон.| INT  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`mask`| Выдаёт однородную маску с указанными размерами и значением.| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SolidMask/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SolidMask.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SolidMask)

[Преобразовать маску в изображение](https://docs.comfy.org/ru/built-in-nodes/MaskToImage)[Пороговая маска](https://docs.comfy.org/ru/built-in-nodes/ThresholdMask)
