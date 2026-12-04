---
url: https://docs.comfy.org/ru/built-in-nodes/LatentRotate/
title: \u041f\u043e\u0432\u0435\u0440\u043d\u0443\u0442\u044c \u043b\u0430\u0442\u0435\u043d\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.478213+00:00
---

# Повернуть латент - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentRotate/

Transform

# Повернуть латент - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentRotate предназначен для поворота скрытых представлений изображений на заданные углы.

Копировать страницуКопировать страницу

Узел LatentRotate предназначен для поворота скрытых представлений изображений на заданные углы. Он абстрагирует сложность манипулирования скрытым пространством для достижения эффектов поворота, позволяя пользователям легко трансформировать изображения в скрытом пространстве генеративной модели.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`образцы`| Параметр ‘samples’ представляет собой скрытые представления изображений, подлежащих повороту. Он имеет решающее значение для определения начальной точки операции поворота.| `LATENT`  
`вращение`| Параметр ‘rotation’ задает угол, на который должны быть повернуты скрытые изображения. Он напрямую влияет на ориентацию результирующих изображений.| COMBO[STRING]  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`latent`| Результатом является модифицированная версия входных скрытых представлений, повернутая на заданный угол.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentRotate/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentRotate.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentRotate)

[Перевернуть латент](https://docs.comfy.org/ru/built-in-nodes/LatentFlip)[Пустая латентная структура Trellis2](https://docs.comfy.org/ru/built-in-nodes/EmptyTrellis2LatentStructure)
