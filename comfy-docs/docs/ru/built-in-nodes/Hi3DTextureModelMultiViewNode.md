---
url: https://docs.comfy.org/ru/built-in-nodes/Hi3DTextureModelMultiViewNode/
title: Hi3D: \u0422\u0435\u043a\u0441\u0442\u0443\u0440\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c (\u043d\u0435\u0441\u043a\u043e\u043b\u044c\u043a\u043e \u0432\u0438\u0434\u043e\u0432) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:30.787612+00:00
---

# Hi3D: Текстурировать модель (несколько видов) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Hi3DTextureModelMultiViewNode/

3d

# Hi3D: Текстурировать модель (несколько видов) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Нанесите текстуру на существующую модель GLB по виду спереди и, при необходимости, по видам сзади, слева и справа с помощью Hi3D.

Копировать страницуКопировать страницу

Нанесите текстуру на существующую модель GLB по виду спереди и, при необходимости, по видам сзади, слева и справа с помощью Hi3D. Геометрия сохраняется; виды используются только для управления текстурой.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| Любая модель GLB, с текстурой или без неё. Геометрия сохраняется.| FILE3D| Да| GLB  
`спереди`| Вид модели спереди, задающий новые цвета. Обязателен.| IMAGE| Да| Одно изображение  
`сзади`| Необязательный вид модели сзади.| IMAGE| Нет| Одно изображение  
`слева`| Необязательный вид модели слева.| IMAGE| Нет| Одно изображение  
`справа`| Необязательный вид модели справа.| IMAGE| Нет| Одно изображение  
`pbr`| Добавить карту металличности-шероховатости (по умолчанию: True).| BOOLEAN| Да| True или False  
`seed`| Сид, управляющий повторным запуском узла; результаты недетерминированы независимо от сида (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Примечание:** Входной файл должен быть в формате GLB. Узел проверяет формат перед загрузкой и отклоняет всё остальное. Обязателен только `front`; подключите любую комбинацию `back`, `left` и `right`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`GLB`| Перекрашенная модель в формате GLB.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DTextureModelMultiViewNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `6de4c671c100724b5c7a46483f559133adef1543045c37bff7d83f607ad8fb47`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Hi3DTextureModelMultiViewNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Hi3DTextureModelMultiViewNode)

[Hi3D: Разделить модель](https://docs.comfy.org/ru/built-in-nodes/Hi3DSplitModelNode)[Hi3D: Текстурирование модели](https://docs.comfy.org/ru/built-in-nodes/Hi3DTextureModelNode)
