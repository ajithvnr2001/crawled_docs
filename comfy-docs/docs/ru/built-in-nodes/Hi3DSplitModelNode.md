---
url: https://docs.comfy.org/ru/built-in-nodes/Hi3DSplitModelNode/
title: Hi3D: \u0420\u0430\u0437\u0434\u0435\u043b\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:30.567936+00:00
---

# Hi3D: Разделить модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Hi3DSplitModelNode/

3d

# Hi3D: Разделить модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Разрежьте модель на печатаемые части с помощью Hi3D.

Копировать страницуКопировать страницу

Разрежьте модель на печатаемые части с помощью Hi3D. Каждая часть возвращается как отдельный меш в одном файле GLB, поэтому файл открывается как набор в 3D-просмотрщике или слайсере.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`3D-модель`| Модель для разделения. GLB, STL или OBJ, до 200 МБ.| FILE3D| Да| GLB  
STL  
OBJ  
`режим`| `"character"` разделяет фигуру по схеме частей, `"general"` разделяет любую модель на части по форме. При выборе режима отображаются его собственные входы.| DYNAMIC_COMBO| Да| `"character"`  
`"general"`  
`сид`| Seed, управляющий повторным запуском узла; результаты недетерминированы независимо от seed (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
### Входы режима Character

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`template`| Схема разбиения фигуры на части (по умолчанию: `"6 parts: head, torso, 2 arms, 2 legs"`).| COMBO| Да| `"2 parts: head, body"`  
`"3 parts: head, torso with arms, legs"`  
`"4 parts: head, torso with arms, 2 legs"`  
`"4 parts: head with torso, 2 arms, legs"`  
`"5 parts: head with torso, 2 arms, 2 legs"`  
`"6 parts: head, torso, 2 arms, 2 legs"`  
`joint`| Стиль соединения частей (по умолчанию: `"ball"`).| COMBO| Да| `"none"`  
`"ball"`  
`"dovetail"`  
`"pin"`  
`merge_joints`| Прикреплять соединения к частям, а не делать их отдельными деталями (по умолчанию: True). Игнорируется, когда `joint` имеет значение `"none"`.| BOOLEAN| Да| True / False  
  
### Входы режима General

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`detail`| Насколько мелко разбивается модель (по умолчанию: `"medium"`).| COMBO| Да| `"low"`  
`"medium"`  
`"high"`  
  
**Примечание:** Входной файл должен быть GLB, STL или OBJ. Узел проверяет формат перед загрузкой и отклоняет другие форматы.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`GLB`| Один файл GLB, в котором каждая часть представлена отдельным мешем.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DSplitModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `d1f50abfffe008c836d4d58146494d8cdd42ba89c130f51b62305032b6851e20`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Hi3DSplitModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Hi3DSplitModelNode)

[Hi3D: Многоцветная модель](https://docs.comfy.org/ru/built-in-nodes/Hi3DMulticolorModelNode)[Hi3D: Текстурировать модель (несколько видов)](https://docs.comfy.org/ru/built-in-nodes/Hi3DTextureModelMultiViewNode)
