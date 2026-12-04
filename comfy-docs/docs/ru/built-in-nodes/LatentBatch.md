---
url: https://docs.comfy.org/ru/built-in-nodes/LatentBatch/
title: \u041f\u0430\u0440\u0442\u0438\u044f \u043b\u0430\u0442\u0435\u043d\u0442\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:34.599163+00:00
---

# Партия латентов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentBatch/

Batch

# Партия латентов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentBatch предназначен для объединения двух наборов скрытых (латентных) выборок в один пакет с возможностью изменения размера одного набора для

Копировать страницуКопировать страницу

Узел LatentBatch предназначен для объединения двух наборов скрытых (латентных) выборок в один пакет с возможностью изменения размера одного набора для соответствия размерам другого перед объединением. Эта операция упрощает комбинирование различных скрытых представлений для дальнейшей обработки или задач генерации.

## Входные данные

Параметр| Описание| Тип данных  
---|---|---  
`образцы1`| Первый набор скрытых выборок для объединения. Играет ключевую роль в определении окончательной формы объединённого пакета.| `LATENT`  
`образцы2`| Второй набор скрытых выборок для объединения. Если его размеры отличаются от первого набора, он изменяется для обеспечения совместимости перед объединением.| `LATENT`  
  
## Выходные данные

Параметр| Описание| Тип данных  
---|---|---  
`latent`| Объединённый набор скрытых выборок, теперь скомбинированный в один пакет для дальнейшей обработки.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentBatch/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentBatch.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentBatch)

[Пакет латентных](https://docs.comfy.org/ru/built-in-nodes/BatchLatentsNode)[Латент из партии](https://docs.comfy.org/ru/built-in-nodes/LatentFromBatch)
