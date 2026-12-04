---
url: https://docs.comfy.org/ru/built-in-nodes/VeedRemoveVideoBackgroundNode/
title: VEED \u0423\u0434\u0430\u043b\u0435\u043d\u0438\u0435 \u0444\u043e\u043d\u0430 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.196870+00:00
---

# VEED Удаление фона видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VeedRemoveVideoBackgroundNode/

Video

# VEED Удаление фона видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Вырежьте объект из видео с помощью VEED и получите кадры вместе с альфа-маской.

Копировать страницуКопировать страницу

Вырежьте объект из видео с помощью VEED и получите кадры вместе с альфа-маской. Используйте два выхода для композитинга или передайте их через Join Image with Alpha и Save WEBM, чтобы записать видео с прозрачностью. Выберите `"standard"` для лучших краёв на любом фоне, `"fast"`, когда важна скорость, или `"green screen"` для материала, снятого на зелёном фоне.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель сегментации: `"standard"` — для любого фона с наилучшими краями и выводом до 3840x2160, `"fast"` — для более быстрого результата до 1920x1080, или `"green screen"` — для удаления зелёного фона до 3840x2160. Видео большего размера уменьшаются. При выборе варианта отображаются его параметры.| DYNAMIC_COMBO| Да| `"standard"`  
`"fast"`  
`"green screen"`  
`video`| Видео, из которого нужно вырезать объект. До 60 секунд.| VIDEO| Да| До 60 секунд  
`refine_foreground_edges`| Более чистые края на волосах, шерсти и мелких деталях. При отключении снижается стоимость. Доступно для `"standard"` и `"fast"` (по умолчанию: True).| BOOLEAN| Да| false  
true  
`subject_is_person`| Отключите, если объект съёмки — предмет или животное. Доступно для `"standard"` и `"fast"` (по умолчанию: True).| BOOLEAN| Да| false  
true  
`spill_suppression_strength`| Насколько сильно удаляется зелёный оттенок с объекта. Увеличьте, если остаются зелёные пятна; уменьшите, если цвета объекта смещаются. Доступно для `"green screen"` (по умолчанию: 0.8).| FLOAT| Да| от 0.0 до 1.0 (шаг 0.01)  
  
Клип ограничен 60 секундами; более длинные видео отклоняются с ошибкой. Маска равна 1 там, где фон был удалён, поэтому используйте Invert Mask перед Image Composite Masked, если хотите вместо этого сохранить объект.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`images`| Кадры видео с удалённым фоном.| IMAGE  
`mask`| 1 там, где фон был удалён, для каждого кадра.| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedRemoveVideoBackgroundNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `1bf52a380ab09437a5a57f70215856d4ea0055f78ce8b42fe2a2b87d686e8d26`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VeedRemoveVideoBackgroundNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VeedRemoveVideoBackgroundNode)

[VEED Липсинк 2.0](https://docs.comfy.org/ru/built-in-nodes/VeedLipsyncNode)[Управление камерой MiniMax H3 Max](https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuo03MaxCameraControlNode)
