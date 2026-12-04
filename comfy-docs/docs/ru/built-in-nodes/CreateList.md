---
url: https://docs.comfy.org/ru/built-in-nodes/CreateList/
title: \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u0441\u043f\u0438\u0441\u043e\u043a - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:16.753939+00:00
---

# Создать список - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreateList/

Utilities

# Создать список - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Create List объединяет несколько входов в единый последовательный список.

Копировать страницуКопировать страницу

Узел Create List объединяет несколько входов в единый последовательный список. Он принимает любое количество входных слотов с одинаковым типом данных и конкатенирует их элементы в порядке подключения слотов. Результатом является один список, содержащий все подключённые элементы.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`входные данные`| Переменное количество входных слотов с именами `input`, `input_2`, `input_3` и так далее. Каждый слот принимает список элементов одного типа данных (например, все IMAGE или все STRING). Новые слоты создаются автоматически по мере необходимости. Узел объединяет списки в порядке слотов.| Any| Да| Любое количество слотов; каждый слот принимает любое количество элементов  
  
**Примечание:** Все подключённые входы должны иметь один и тот же тип данных. Каждый подключённый слот предоставляет список элементов, и узел объединяет списки в порядке слотов (`input`, затем `input_2`, затем `input_3`, …). Узел также можно найти по псевдонимам «Image Iterator», «Text Iterator» и «Iterator».

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`list`| Единый список, содержащий все элементы из подключённых входов, объединённые в порядке предоставления слотов. Тип данных выхода совпадает с типом данных входа.| Any  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreateList/ru.md)

* * *

**Source fingerprint (SHA-256):** `4824fa6af46ab08cd3c10b033dbb3e43682b468e1dbd934fffb571349e025b96`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreateList.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreateList)

[Создать ограничивающие рамки](https://docs.comfy.org/ru/built-in-nodes/CreateBoundingBoxes)[Редактор кривых](https://docs.comfy.org/ru/built-in-nodes/CurveEditor)
