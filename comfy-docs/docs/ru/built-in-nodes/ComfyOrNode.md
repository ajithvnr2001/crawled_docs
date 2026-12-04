---
url: https://docs.comfy.org/ru/built-in-nodes/ComfyOrNode/
title: \u0418\u041b\u0418 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.132410+00:00
---

# ИЛИ - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfyOrNode/

Logic

# ИЛИ - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Or выполняет операцию логического ИЛИ над набором входных значений.

Копировать страницуКопировать страницу

Узел Or выполняет операцию логического ИЛИ над набором входных значений. Он возвращает `true`, если любое из предоставленных значений считается истинным в соответствии со стандартными правилами истинности Python.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`значения`| Расширяемая коллекция значений для проверки на истинность. Каждый добавленный входной слот именуется `value_1`, `value_2` и так далее. Узел возвращает `true`, если любое из этих значений является истинным.| ANY| Да| 1 или более значений  
  
**Примечание:** Узел принимает минимум 1 входное значение. При необходимости вы можете добавить дополнительные входы с помощью функции авторасширения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`BOOLEAN`| Возвращает `true`, если хотя бы одно из входных значений является истинным; возвращает `false`, если все входные значения являются ложными.| BOOLEAN  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyOrNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `f673aa2b0d754f55c51ba9c9ceea7d9de9a21d2e7308bd1281b4d4461243e4ad`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfyOrNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfyOrNode)

[Не](https://docs.comfy.org/ru/built-in-nodes/ComfyNotNode)[Переключатель](https://docs.comfy.org/ru/built-in-nodes/ComfySwitchNode)
