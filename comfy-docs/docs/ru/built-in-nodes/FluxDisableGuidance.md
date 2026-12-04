---
url: https://docs.comfy.org/ru/built-in-nodes/FluxDisableGuidance/
title: FluxDisableGuidance - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:21.865298+00:00
---

# FluxDisableGuidance - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FluxDisableGuidance/

FLUX

# FluxDisableGuidance - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел полностью отключает guidance-эмбеддинг в моделях Flux и Flux-подобных.

Копировать страницуКопировать страницу

Этот узел полностью отключает guidance-эмбеддинг в моделях Flux и Flux-подобных. Он принимает данные кондиционирования на вход и устанавливает значение guidance в None, тем самым отключая кондиционирование на основе guidance для процесса генерации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`conditioning`| Данные кондиционирования для обработки и удаления из них guidance| CONDITIONING| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`conditioning`| Изменённые данные кондиционирования с отключённым guidance| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxDisableGuidance/ru.md)

* * *

**Source fingerprint (SHA-256):** `da3286194f9f5e7e49dd7047d6b0a0c97bb2570eaa9281abbd3992a743302fbf`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FluxDisableGuidance.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FluxDisableGuidance)

[Промпт макета FLUX 3 Image](https://docs.comfy.org/ru/built-in-nodes/Flux3LayoutPrompt)[Направление Flux](https://docs.comfy.org/ru/built-in-nodes/FluxGuidance)
