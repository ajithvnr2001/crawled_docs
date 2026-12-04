---
url: https://docs.comfy.org/ru/built-in-nodes/BeebleSwitchXImageEdit/
title: Beeble SwitchX \u0420\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:06.868422+00:00
---

# Beeble SwitchX Редактирование изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BeebleSwitchXImageEdit/

Beeble

# Beeble SwitchX Редактирование изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Редактирование одного изображения с помощью Beeble SwitchX.

Копировать страницуКопировать страницу

## Обзор

Редактирование одного изображения с помощью Beeble SwitchX. Этот узел может заменять любые элементы сцены (фон, освещение, костюм), сохраняя пиксели исходного объекта. Укажите референсное изображение и/или текстовый запрос для описания нового вида. Максимальное разрешение составляет примерно 2,77 мегапикселя.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Исходное изображение для редактирования.| IMAGE| Да| -  
`промпт`| Текстовое описание желаемого нового вида (например, “рыцарь в сияющих доспехах”).| STRING| Да| -  
`alpha_mode`| Способ обработки альфа-канала. “select” использует ключевой кадр для выделения объекта, “fill” заменяет всё изображение без отдельного альфа-канала, “custom” использует маску, предоставленную пользователем.| COMBO| Да| `"select"`  
`"fill"`  
`"custom"`  
`максимальное разрешение`| Максимальное разрешение выходного изображения. Более высокое разрешение требует больше кредитов.| COMBO| Да| `"1080p"`  
`"720p"`  
`seed`| Значение зерна для воспроизводимости результатов.| INT| Да| -  
`референс-изображение`| Дополнительное референсное изображение для управления стилем или внешним видом новых элементов сцены.| IMAGE| Нет| -  
  
**Примечание о`alpha_mode`:** Если `alpha_mode` установлен в `"select"`, необходимо также указать `alpha_keyframe` (изображение ключевого кадра для выделения объекта). Если установлен в `"custom"`, необходимо указать `alpha_mask` (маска, созданная пользователем). Если установлен в `"fill"`, ввод альфа-канала не требуется.

## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Отредактированное изображение с заменёнными элементами сцены.| IMAGE  
`alpha`| Альфа-канал, используемый Beeble. Пуст для режима “fill”, который не имеет отдельного альфа-канала.| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BeebleSwitchXImageEdit/ru.md)

* * *

**Source fingerprint (SHA-256):** `41f23435686626e3ade28708fcb1da192ded347b210080ee9b17834ea8b727fb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BeebleSwitchXImageEdit.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BeebleSwitchXImageEdit)

[ByteDanceSeedAudio15VideoTranslation](https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedAudio15VideoTranslation)[Flux.2 Image](https://docs.comfy.org/ru/built-in-nodes/Flux2ImageNode)
