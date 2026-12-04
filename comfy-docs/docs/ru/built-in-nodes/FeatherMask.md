---
url: https://docs.comfy.org/ru/built-in-nodes/FeatherMask/
title: \u041f\u0435\u0440\u043d\u0430\u0442\u0430\u044f \u043c\u0430\u0441\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.489874+00:00
---

# Пернатая маска - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FeatherMask/

Mask

# Пернатая маска - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел FeatherMask применяет эффект размытия (feathering) к краям заданной маски

Копировать страницуКопировать страницу

Узел `FeatherMask` применяет эффект размытия (feathering) к краям заданной маски, плавно изменяя прозрачность краев в зависимости от указанных расстояний от каждого края. Это создает более мягкий и плавный эффект перехода.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`маска`| Маска, к которой будет применен эффект размытия. Определяет область изображения, на которую повлияет размытие.| MASK  
`слева`| Задает расстояние от левого края, в пределах которого будет применяться эффект размытия.| INT  
`сверху`| Задает расстояние от верхнего края, в пределах которого будет применяться эффект размытия.| INT  
`справа`| Задает расстояние от правого края, в пределах которого будет применяться эффект размытия.| INT  
`снизу`| Задает расстояние от нижнего края, в пределах которого будет применяться эффект размытия.| INT  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`маска`| Результат — измененная версия входной маски с эффектом размытия, примененным к ее краям.| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FeatherMask/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FeatherMask.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FeatherMask)

[Обрезать маску](https://docs.comfy.org/ru/built-in-nodes/CropMask)[Увеличить маску](https://docs.comfy.org/ru/built-in-nodes/GrowMask)
