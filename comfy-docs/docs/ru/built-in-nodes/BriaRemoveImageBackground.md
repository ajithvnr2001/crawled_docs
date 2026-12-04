---
url: https://docs.comfy.org/ru/built-in-nodes/BriaRemoveImageBackground/
title: Bria \u0423\u0434\u0430\u043b\u0438\u0442\u044c \u0444\u043e\u043d \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:08.432377+00:00
---

# Bria Удалить фон изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BriaRemoveImageBackground/

Bria

# Bria Удалить фон изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел удаляет фон с изображения с помощью сервиса Bria RMBG 2.0 или RMBG 3.0.

Копировать страницуКопировать страницу

Этот узел удаляет фон с изображения с помощью сервиса Bria RMBG 2.0 или RMBG 3.0. Он отправляет изображение во внешний API для обработки и возвращает результат с удалённым фоном.

## Входы

Селектор `moderation` открывает дополнительные параметры модерации, когда для него установлено значение `"true"`.

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение, из которого будет удалён фон.| IMAGE| Да| -  
`модерация`| Настройки модерации. Когда установлено значение `"true"`, становятся доступны дополнительные параметры модерации.| DYNAMIC_COMBO| Да| `"false"`  
`"true"`  
`seed`| Параметр `seed` управляет тем, должен ли узел повторно выполняться; одно и то же изображение всегда даёт одинаковый результат независимо от seed. По умолчанию: `0`.| INT| Да| 0 до 2147483647  
`модель`| Модель удаления фона. По умолчанию `"RMBG2"`; `"RMBG3"` использует более новую модель Bria RMBG 3.0.| COMBO| Нет| `"RMBG2"`  
`"RMBG3"`  
  
### Входы Moderation “true”

Эти параметры появляются только когда для `moderation` установлено значение `"true"`. Опция `"false"` не добавляет дополнительных входов.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`visual_input_moderation`| Включает модерацию визуального содержимого для входного изображения. По умолчанию: `False`.| BOOLEAN| Нет| -  
`visual_output_moderation`| Включает модерацию визуального содержимого для выходного изображения. По умолчанию: `True`.| BOOLEAN| Нет| -  
  
**Примечание:** Параметры `visual_input_moderation` и `visual_output_moderation` зависят от параметра `moderation`. Они активны только когда для `moderation` установлено значение `"true"`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Обработанное изображение с удалённым фоном.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaRemoveImageBackground/ru.md)

* * *

**Source fingerprint (SHA-256):** `82f7ec2ac2d1579a3da009b464bce7c56fa2d7b1f599744d6158177ecd462cb2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BriaRemoveImageBackground.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BriaRemoveImageBackground)

[Bria: изменить освещение](https://docs.comfy.org/ru/built-in-nodes/BriaRelight)[Bria: заменить фон изображения](https://docs.comfy.org/ru/built-in-nodes/BriaReplaceImageBackground)
