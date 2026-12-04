---
url: https://docs.comfy.org/ru/built-in-nodes/BriaGuidedRemoveBackground/
title: \u0423\u043f\u0440\u0430\u0432\u043b\u044f\u0435\u043c\u043e\u0435 \u0443\u0434\u0430\u043b\u0435\u043d\u0438\u0435 \u0444\u043e\u043d\u0430 Bria - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:08.052768+00:00
---

# Управляемое удаление фона Bria - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BriaGuidedRemoveBackground/

Image

# Управляемое удаление фона Bria - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел удаляет фон с изображения с помощью Bria, сохраняя то, что описано в промпте.

Копировать страницуКопировать страницу

Этот узел удаляет фон с изображения с помощью Bria, сохраняя то, что описано в промпте. Исходные пиксели возвращаются в полном разрешении с новым альфа-каналом вместо повторного рендеринга, поэтому мелкие детали и края сохраняются. Промпт, который ничему не соответствует, возвращает полностью прозрачное изображение. Для простого вырезания без указаний Bria Remove Image Background обходится дешевле.

## Входы

Селектор `moderation` открывает дополнительные параметры модерации, если установлен в `"true"`.

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Изображение для вырезания.| IMAGE| Да| -  
`prompt`| Что сохранить и, при необходимости, что удалить или ограничить, например ‘человек с ковриком и растением’, ‘женщина за столом без лампы’ или ‘только стул’. Не должен быть пустым. Если ничего не соответствует промпту, результат будет полностью прозрачным. По умолчанию: `""` (пустая строка).| STRING| Да| 1 символ или больше  
`модерация`| Настройки модерации. Если установлено в `"true"`, становятся доступны флаги визуальной модерации, приведённые ниже.| DYNAMIC_COMBO| Да| `"false"`  
`"true"`  
  
### Входы при `moderation` = `"true"`

Эти параметры появляются только когда `moderation` установлен в `"true"`. Опция `"false"` не добавляет дополнительных входов.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`visual_input_moderation`| Включает модерацию содержимого входного изображения. По умолчанию: `False`.| BOOLEAN| Нет| True / False  
`visual_output_moderation`| Включает модерацию содержимого сгенерированного изображения. По умолчанию: `False`.| BOOLEAN| Нет| True / False  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Вырезанное изображение: исходные пиксели с новым альфа-каналом.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaGuidedRemoveBackground/ru.md)

* * *

**Source fingerprint (SHA-256):** `210fa214a0d0d8ad19a15ea4f6baa9f13499bc4c3767e270f19f2a08d67e25ac`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BriaGuidedRemoveBackground.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BriaGuidedRemoveBackground)

[WaveSpeed Апскейл Изображения](https://docs.comfy.org/ru/built-in-nodes/WavespeedImageUpscaleNode)[Bria FIBO 2.0 Image Generate](https://docs.comfy.org/ru/built-in-nodes/BriaImageGenerate)
