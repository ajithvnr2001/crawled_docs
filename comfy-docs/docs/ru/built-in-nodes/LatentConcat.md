---
url: https://docs.comfy.org/ru/built-in-nodes/LatentConcat/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u0435 \u043b\u0430\u0442\u0435\u043d\u0442\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:34.935674+00:00
---

# Объединение латентов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentConcat/

Advanced

# Объединение латентов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentConcat объединяет два латентных сэмпла, соединяя их вдоль выбранного измерения.

Копировать страницуКопировать страницу

Узел LatentConcat объединяет два латентных сэмпла, соединяя их вдоль выбранного измерения. Он принимает два латентных входных сэмпла и конкатенирует их по оси x, y или t, с возможностью управлять порядком размещения сэмплов. Узел автоматически выравнивает размер пакета второго входного сэмпла до размера пакета первого перед выполнением конкатенации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`сэмплы1`| Первый латентный сэмпл для конкатенации| LATENT| Да| -  
`сэмплы2`| Второй латентный сэмпл для конкатенации| LATENT| Да| -  
`измерение`| Измерение, вдоль которого выполняется конкатенация латентных сэмплов. Положительные значения (x, y, t) размещают `samples1` перед `samples2` в результате. Отрицательные значения (-x, -y, -t) размещают `samples2` перед `samples1`. Соответствие измерений: x = ширина, y = высота, t = время/кадры| COMBO| Да| `"x"`  
`"-x"`  
`"y"`  
`"-y"`  
`"t"`  
`"-t"`  
  
**Примечание:** Второй латентный сэмпл (`samples2`) автоматически повторяется по мере необходимости, чтобы соответствовать размеру пакета первого латентного сэмпла (`samples1`) перед конкатенацией.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Конкатенированные латентные сэмплы, полученные в результате объединения двух входных сэмплов вдоль указанного измерения| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentConcat/ru.md)

* * *

**Source fingerprint (SHA-256):** `dfe27f76ad12e16623d62c9e7f0b2772df6ecadb543a4eee430bc38ab04a12f2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentConcat.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentConcat)

[Поведение сида партии латентов](https://docs.comfy.org/ru/built-in-nodes/LatentBatchSeedBehavior)[Разрез латента](https://docs.comfy.org/ru/built-in-nodes/LatentCut)
