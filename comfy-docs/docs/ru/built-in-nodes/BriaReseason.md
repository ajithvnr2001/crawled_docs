---
url: https://docs.comfy.org/ru/built-in-nodes/BriaReseason/
title: Bria: \u0441\u043c\u0435\u043d\u0430 \u0441\u0435\u0437\u043e\u043d\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:09.132793+00:00
---

# Bria: смена сезона - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BriaReseason/

Bria

# Bria: смена сезона - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел переносит изображение в другой сезон с помощью Bria.

Копировать страницуКопировать страницу

Этот узел переносит изображение в другой сезон с помощью Bria. Вся сцена рендерится заново, поэтому пейзаж может измениться не только в пределах сезонных изменений. Bria заново рендерит весь кадр с разрешением около 1 мегапикселя, поэтому результат не совпадает с входным изображением попиксельно.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Изображение, которое нужно перенести в другой сезон. Перед отправкой изображения любой альфа-канал удаляется.| IMAGE| Да| -  
`сезон`| Сезон, который нужно применить.| COMBO| Да| `"spring"`  
`"summer"`  
`"autumn"`  
`"winter"`  
`модерация`| Настройки модерации. Определяет, будут ли для этого запроса настроены параметры модерации контента.| DYNAMIC_COMBO| Да| `"false"`  
`"true"`  
  
### Входы модерации

Эти параметры появляются, когда `moderation` установлен в `"true"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`visual_input_moderation`| Включает модерацию контента для входного изображения (по умолчанию: false).| BOOLEAN| Нет| true  
false  
`visual_output_moderation`| Включает модерацию контента для сгенерированного выходного изображения (по умолчанию: false).| BOOLEAN| Нет| true  
false  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Изображение, заново отрендеренное в выбранном сезоне.| IMAGE  
`structured_prompt`| Структурированное описание отредактированного изображения для последующего редактирования с помощью Bria FIBO Image Edit.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaReseason/ru.md)

* * *

**Source fingerprint (SHA-256):** `3bb9ee1c00c91759cc6f972e2ba8708ae73a186f4b66bf6669937e561efad0a4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BriaReseason.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BriaReseason)

[Bria: замена объекта](https://docs.comfy.org/ru/built-in-nodes/BriaReplaceObject)[Bria: восстановление фото](https://docs.comfy.org/ru/built-in-nodes/BriaRestorePhoto)
