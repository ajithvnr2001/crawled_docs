---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyTrellis2LatentStructure/
title: \u041f\u0443\u0441\u0442\u0430\u044f \u043b\u0430\u0442\u0435\u043d\u0442\u043d\u0430\u044f \u0441\u0442\u0440\u0443\u043a\u0442\u0443\u0440\u0430 Trellis2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.066720+00:00
---

# Пустая латентная структура Trellis2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyTrellis2LatentStructure/

Trellis

# Пустая латентная структура Trellis2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создает пустую латентную структуру для модели Trellis2, в которой все значения установлены в ноль.

Копировать страницуКопировать страницу

Этот узел создает пустую латентную структуру для модели Trellis2, в которой все значения установлены в ноль. Он создает пустой 3D-тензор латентного пространства с 32 каналами и разрешением 16×16×16, размер которого соответствует указанному количеству элементов в пакете.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`batch_size`| Количество латентных изображений в пакете (по умолчанию: 1).| INT| Да| 1 до 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Пустая латентная структура Trellis2. Образцы представляют собой тензор, заполненный нулями, с формой (batch_size, 32, 16, 16, 16), а тип латентного пространства установлен как «trellis2».| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyTrellis2LatentStructure/ru.md)

* * *

**Source fingerprint (SHA-256):** `a551f0e05e58b025df03a3babee36f57fd900b5e02926fbdbd67a512ebead078`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyTrellis2LatentStructure.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyTrellis2LatentStructure)

[Повернуть латент](https://docs.comfy.org/ru/built-in-nodes/LatentRotate)[Декодирование формы Trellis2 VAE](https://docs.comfy.org/ru/built-in-nodes/VaeDecodeShapeTrellis)
