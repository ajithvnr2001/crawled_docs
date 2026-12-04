---
url: https://docs.comfy.org/ru/built-in-nodes/GetItemFromList/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c \u044d\u043b\u0435\u043c\u0435\u043d\u0442 \u0438\u0437 \u0441\u043f\u0438\u0441\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.494195+00:00
---

# Получить элемент из списка - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GetItemFromList/

Utilities

# Получить элемент из списка - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел возвращает один элемент из списка, выбранный по его позиции.

Копировать страницуКопировать страницу

Этот узел возвращает один элемент из списка, выбранный по его позиции. Вы предоставляете список и номер индекса нужного элемента, и узел выводит этот элемент. Это полезно для выбора одного конкретного элемента из группы значений, например определённого изображения из пакета.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`list`| Список значений, из которого нужно выбрать. Поскольку этот узел отмечен как принимающий список на вход, подключённое значение обрабатывается как группа элементов.| Любой тип| Да| Любой список значений  
`index`| Позиция возвращаемого элемента. Значение начинается с 0, поэтому `0` возвращает первый элемент, `1` — второй и так далее (по умолчанию: 0).| INT| Да| Любой целочисленный индекс  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`OUTPUT`| Единственный элемент, расположенный по заданному `index` в предоставленном `list`.| Любой тип  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetItemFromList/ru.md)

* * *

**Source fingerprint (SHA-256):** `11c1c90fed0e29f1110b4c1dda64d60797aff38d7f3af69f76b74e94fe94e976`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GetItemFromList.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GetItemFromList)

[Пользовательская комбинация](https://docs.comfy.org/ru/built-in-nodes/CustomCombo)[Гистограмма изображения](https://docs.comfy.org/ru/built-in-nodes/ImageHistogram)
