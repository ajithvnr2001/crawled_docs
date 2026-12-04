---
url: https://docs.comfy.org/ru/built-in-nodes/LoopProgress/
title: LoopProgress - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.383902+00:00
---

# LoopProgress - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoopProgress/

расширенный

# LoopProgress - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

LoopProgress — это вспомогательный узел только для разработки, который сообщает о прогрессе цикла интерфейсу сервера ComfyUI.

Копировать страницуКопировать страницу

LoopProgress — это вспомогательный узел только для разработки, который сообщает о прогрессе цикла интерфейсу сервера ComfyUI. При каждом выполнении он отправляет клиенту текст “Iteration X / Y” и возвращает текущую позицию итерации без изменений, что позволяет размещать его внутри цикла, не изменяя поток данных.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`start_id`| Идентификатор экземпляра промпта/цикла, к которому относится сообщение о прогрессе. Первый элемент переданного списка используется, чтобы направить текст прогресса в правильное выполняемое исполнение.| STRING| Да| -  
`position`| Текущая позиция итерации (индекс). Первый элемент переданного списка используется в сообщении о прогрессе и также возвращается как выход.| INT| Да| -  
`total`| Общее количество итераций. Используется вместе с `position` для формирования сообщения о прогрессе “Iteration X / Y”.| INT| Да| -  
  
Примечание: этот узел объявлен с list-входами (`is_input_list=True`) и принимает все входы, поэтому каждое подключённое значение рассматривается как список, и читается только его первый элемент. Узел выполняется всегда (его входной отпечаток фиксирован), поэтому он перезапускается на каждом проходе цикла.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`position`| Текущая позиция итерации, передаваемая без изменений из входа `position`.| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoopProgress/ru.md)

* * *

**Source fingerprint (SHA-256):** `505ba814b93533679516b4f4239f5eee0dbac125d7ea16746c6cdbb7a68f803d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoopProgress.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoopProgress)

[LoopIteration](https://docs.comfy.org/ru/built-in-nodes/LoopIteration)[LoopResult](https://docs.comfy.org/ru/built-in-nodes/LoopResult)
