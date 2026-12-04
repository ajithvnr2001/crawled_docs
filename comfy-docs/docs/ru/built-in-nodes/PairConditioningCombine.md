---
url: https://docs.comfy.org/ru/built-in-nodes/PairConditioningCombine/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u0435 \u043f\u0430\u0440 \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:47.846135+00:00
---

# Объединение пар кондиционирования - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PairConditioningCombine/

Cond Pair

# Объединение пар кондиционирования - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PairConditioningCombine объединяет две отдельные пары кондиционирования (каждая состоит из положительного и отрицательного кондиционирования) в одну

Копировать страницуКопировать страницу

Узел PairConditioningCombine объединяет две отдельные пары кондиционирования (каждая состоит из положительного и отрицательного кондиционирования) в одну комбинированную пару. Он принимает положительное и отрицательное кондиционирование из двух разных источников и объединяет их с помощью внутренней логики ComfyUI, выводя одно итоговое положительное и одно итоговое отрицательное кондиционирование. Этот узел является экспериментальным и предназначен для продвинутых рабочих процессов манипуляции кондиционированием.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`положительный_A`| Первый вход положительного кондиционирования| CONDITIONING| Да| -  
`отрицательный_A`| Первый вход отрицательного кондиционирования| CONDITIONING| Да| -  
`положительный_B`| Второй вход положительного кондиционирования| CONDITIONING| Да| -  
`отрицательный_B`| Второй вход отрицательного кондиционирования| CONDITIONING| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`положительный`| Выход комбинированного положительного кондиционирования| CONDITIONING  
`отрицательный`| Выход комбинированного отрицательного кондиционирования| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PairConditioningCombine/ru.md)

* * *

**Source fingerprint (SHA-256):** `34c14207930ba31fea054b2e641e9666e738ed786aa117449c4a27667bde41b1`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PairConditioningCombine.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PairConditioningCombine)

[Установить хуки CLIP](https://docs.comfy.org/ru/built-in-nodes/SetClipHooks)[Установить свойства пар кондиционирования](https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetProperties)
