---
url: https://docs.comfy.org/ru/built-in-nodes/LumaConceptsNode/
title: LumaConceptsNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.359888+00:00
---

# LumaConceptsNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LumaConceptsNode/

Luma

# LumaConceptsNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Содержит один или несколько концептов камеры для использования с узлами Luma Text to Video и Luma Image to Video.

Копировать страницуКопировать страницу

Содержит один или несколько концептов камеры для использования с узлами Luma Text to Video и Luma Image to Video. Этот узел позволяет выбрать до четырех концептов камеры и, при необходимости, объединить их с существующими цепочками концептов. **Примечание:** В исходном коде этот узел помечен как устаревший.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`concept1`| Выбор первого концепта камеры из доступных концептов Luma| STRING| Да| Доступно несколько опций  
Включает опцию “None”  
`concept2`| Выбор второго концепта камеры из доступных концептов Luma| STRING| Да| Доступно несколько опций  
Включает опцию “None”  
`concept3`| Выбор третьего концепта камеры из доступных концептов Luma| STRING| Да| Доступно несколько опций  
Включает опцию “None”  
`concept4`| Выбор четвертого концепта камеры из доступных концептов Luma| STRING| Да| Доступно несколько опций  
Включает опцию “None”  
`luma_concepts`| Дополнительные концепты камеры для добавления к выбранным здесь| LUMA_CONCEPTS| Нет| Н/Д  
  
**Примечание:** Все параметры концептов (`concept1` – `concept4`) могут быть установлены в значение “None”, если вы не хотите использовать все четыре слота для концептов. Узел объединит любые переданные `luma_concepts` с выбранными концептами для создания комбинированной цепочки концептов.

## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`luma_concepts`| Комбинированная цепочка концептов камеры, содержащая все выбранные концепты| LUMA_CONCEPTS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaConceptsNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `fc9da6288e29d89519f13e2412381ad8d689fc48353a80546a380dbe8f979037`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LumaConceptsNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LumaConceptsNode)

[LTX 2.5 Текст в Видео](https://docs.comfy.org/ru/built-in-nodes/LtxApi25TextToVideo)[LumaImageToVideoNode](https://docs.comfy.org/ru/built-in-nodes/LumaImageToVideoNode)
