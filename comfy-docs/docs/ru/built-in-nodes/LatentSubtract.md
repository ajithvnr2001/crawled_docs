---
url: https://docs.comfy.org/ru/built-in-nodes/LatentSubtract/
title: \u0412\u044b\u0447\u0435\u0441\u0442\u044c \u043b\u0430\u0442\u0435\u043d\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.579356+00:00
---

# Вычесть латент - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentSubtract/

Advanced

# Вычесть латент - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentSubtract предназначен для вычитания одного латентного представления из другого.

Копировать страницуКопировать страницу

Узел LatentSubtract предназначен для вычитания одного латентного представления из другого. Эта операция может использоваться для манипуляции или изменения характеристик выходных данных генеративных моделей путем удаления признаков или атрибутов, представленных в одном латентном пространстве, из другого.

## Входные данные

Параметр| Описание| Тип данных  
---|---|---  
`образцы1`| Первый набор латентных семплов, из которого производится вычитание. Служит основой для операции вычитания.| `LATENT`  
`образцы2`| Второй набор латентных семплов, который будет вычтен из первого набора. Эта операция может изменить выходные данные генеративной модели путем удаления атрибутов или признаков.| `LATENT`  
  
## Выходные данные

Параметр| Описание| Тип данных  
---|---|---  
`latent`| Результат вычитания второго набора латентных семплов из первого. Это модифицированное латентное представление может использоваться для дальнейших задач генерации.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentSubtract/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentSubtract.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentSubtract)

[Умножить латент](https://docs.comfy.org/ru/built-in-nodes/LatentMultiply)[EmptyARVideoLatent](https://docs.comfy.org/ru/built-in-nodes/EmptyARVideoLatent)
