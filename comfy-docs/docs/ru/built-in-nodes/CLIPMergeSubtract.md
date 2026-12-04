---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPMergeSubtract/
title: \u0412\u044b\u0447\u0438\u0442\u0430\u043d\u0438\u0435 CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.258119+00:00
---

# Вычитание CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPMergeSubtract/

Merging

# Вычитание CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CLIPMergeSubtract выполняет объединение моделей, вычитая веса одной модели CLIP из другой.

Копировать страницуКопировать страницу

Узел CLIPMergeSubtract выполняет объединение моделей, вычитая веса одной модели CLIP из другой. Он создаёт новую модель CLIP, клонируя первую модель и вычитая ключевые патчи из второй модели, с регулируемым множителем для контроля силы вычитания. Это позволяет точно настраивать смешивание моделей, удаляя определённые характеристики из базовой модели.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip1`| Базовая модель CLIP, которая будет клонирована и модифицирована| CLIP| Да| -  
`clip2`| Модель CLIP, чьи ключевые патчи будут вычтены из базовой модели| CLIP| Да| -  
`множитель`| Управляет силой операции вычитания (по умолчанию: 1.0)| FLOAT| Да| -10.0 до 10.0 (step: 0.01)  
  
**Примечание:** Узел исключает параметры `.position_ids` и `.logit_scale` из операции вычитания независимо от значения множителя.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`clip`| Результирующая модель CLIP после вычитания весов второй модели из первой| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPMergeSubtract/ru.md)

* * *

**Source fingerprint (SHA-256):** `62a8cf719c34d9e2b7321f6eeb03c881f0767fd36b80e25e74feff4c0a29045e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPMergeSubtract.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPMergeSubtract)

[Простое слияние CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPMergeSimple)[Сохранить CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPSave)
