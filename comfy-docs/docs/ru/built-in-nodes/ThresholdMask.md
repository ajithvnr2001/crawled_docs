---
url: https://docs.comfy.org/ru/built-in-nodes/ThresholdMask/
title: \u041f\u043e\u0440\u043e\u0433\u043e\u0432\u0430\u044f \u043c\u0430\u0441\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:12.847649+00:00
---

# Пороговая маска - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ThresholdMask/

Mask

# Пороговая маска - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ThresholdMask преобразует маску в бинарную маску путем применения порогового значения.

Копировать страницуКопировать страницу

Узел ThresholdMask преобразует маску в бинарную маску путем применения порогового значения. Он сравнивает каждый пиксель входной маски с заданным пороговым значением и создает новую маску, где пиксели выше порога становятся 1 (белыми), а пиксели ниже или равные порогу становятся 0 (черными).

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`маска`| Входная маска для обработки| MASK| Да| -  
`значение`| Пороговое значение для бинаризации (по умолчанию: 0.5)| FLOAT| Да| 0.0 - 1.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`маска`| Результирующая бинарная маска после пороговой обработки| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ThresholdMask/ru.md)

* * *

**Source fingerprint (SHA-256):** `5c61433c05ef8106d928306b64035078e7598605512f20aaf992255f7b166456`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ThresholdMask.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ThresholdMask)

[Сплошная маска](https://docs.comfy.org/ru/built-in-nodes/SolidMask)[VOIDQuadmaskPreprocess](https://docs.comfy.org/ru/built-in-nodes/VOIDQuadmaskPreprocess)
