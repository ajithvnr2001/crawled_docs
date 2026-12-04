---
url: https://docs.comfy.org/ru/built-in-nodes/ManualSigmas/
title: ManualSigmas - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:39.913029+00:00
---

# ManualSigmas - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ManualSigmas/

Sigmas

# ManualSigmas - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ManualSigmas позволяет вручную задать пользовательскую последовательность уровней шума (сигм) для процесса сэмплирования.

Копировать страницуКопировать страницу

Узел ManualSigmas позволяет вручную задать пользовательскую последовательность уровней шума (сигм) для процесса сэмплирования. Вы вводите список чисел в виде строки, и узел преобразует их в тензор SIGMAS, который может использоваться другими узлами сэмплирования. Это полезно для тестирования или создания определённых расписаний шума.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`сигмы`| Строка, содержащая значения сигм. Узел извлекает все числа из этой строки, включая десятичные и отрицательные значения. Например, “1, 0.5, 0.1” или “1 0.5 0.1”. По умолчанию: “1, 0.5”.| STRING| Да| Любые числовые значения, разделённые запятыми или пробелами  
  
Примечание: Этот узел помечен как экспериментальный.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sigmas`| Тензор, содержащий последовательность значений сигм, извлечённых из входной строки.| SIGMAS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ManualSigmas/ru.md)

* * *

**Source fingerprint (SHA-256):** `19d938ef0eac7343a3138393a039f63632b0763e3884636653c06b91b6f44ed6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ManualSigmas.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ManualSigmas)

[Перевернуть сигмы](https://docs.comfy.org/ru/built-in-nodes/FlipSigmas)[SamplingPercentToSigma](https://docs.comfy.org/ru/built-in-nodes/SamplingPercentToSigma)
