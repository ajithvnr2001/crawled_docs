---
url: https://docs.comfy.org/ru/built-in-nodes/Hi3DMulticolorModelNode/
title: Hi3D: \u041c\u043d\u043e\u0433\u043e\u0446\u0432\u0435\u0442\u043d\u0430\u044f \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:30.625470+00:00
---

# Hi3D: Многоцветная модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Hi3DMulticolorModelNode/

3d

# Hi3D: Многоцветная модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Уменьшает текстурированную модель до нескольких плоских цветов для мультиматериальной 3D-печати с Hi3D.

Копировать страницуКопировать страницу

Уменьшает текстурированную модель до нескольких плоских цветов для мультиматериальной 3D-печати с Hi3D. Каждая цветовая область возвращается как отдельная сетка, поэтому слайсер может назначить ей филамент.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`3D-модель`| Текстурированная модель GLB.| FILE3D| Да| GLB  
`цвета`| Количество сохраняемых плоских цветов; при значении 0 используется столько цветов, сколько требуется модели (по умолчанию: 4).| INT| Да| от 0 до 8  
`формат`| Формат выходного файла. 3MF открывается в слайсерах; предпросмотр отсутствует (по умолчанию: `"GLB"`).| COMBO| Да| `"GLB"`  
`"3MF"`  
`сид`| Сид, управляющий повторным запуском узла; результаты недетерминированы независимо от сида (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`3D-модель`| Перекрашенная модель в выбранном формате.| FILE3D  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DMulticolorModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `6726661a97b5b66d0c8323c0977fb8ca69fc1493e6ea0cfd6405f5c673099988`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Hi3DMulticolorModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Hi3DMulticolorModelNode)

[Hi3D: Из нескольких видов в модель](https://docs.comfy.org/ru/built-in-nodes/Hi3DMultiViewToModelNode)[Hi3D: Разделить модель](https://docs.comfy.org/ru/built-in-nodes/Hi3DSplitModelNode)
