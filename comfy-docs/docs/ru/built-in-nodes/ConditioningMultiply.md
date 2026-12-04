---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningMultiply/
title: Conditioning (Multiply) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.534767+00:00
---

# Conditioning (Multiply) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningMultiply/

Transform

# Conditioning (Multiply) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел умножает значения conditioning на заданный коэффициент, позволяя масштабировать влияние conditioning на процесс генерации.

Копировать страницуКопировать страницу

Этот узел умножает значения conditioning на заданный коэффициент, позволяя масштабировать влияние conditioning на процесс генерации. Он работает путем применения множителя как к основному тензору conditioning, так и к объединенным выходным значениям.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`conditioning`| Данные conditioning, которые необходимо масштабировать| CONDITIONING| Да| -  
`multiplier`| Коэффициент, на который умножаются значения conditioning (по умолчанию: 1.0)| FLOAT| Да| от -100.0 до 100.0 (шаг: 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Масштабированные данные conditioning с умноженными значениями| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningMultiply/ru.md)

* * *

**Source fingerprint (SHA-256):** `8d241e3d5d91e513c24ade5b4bece4bf879fe093a4be6d53dab11a5a0bf55616`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningMultiply.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningMultiply)

[Кондиционирование (Конкатенация)](https://docs.comfy.org/ru/built-in-nodes/ConditioningConcat)[Кондиционирование (Установить область)](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetArea)
