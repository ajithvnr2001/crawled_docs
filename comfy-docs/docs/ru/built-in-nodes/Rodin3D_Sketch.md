---
url: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Sketch/
title: Rodin 3D Generate - \u042d\u0441\u043a\u0438\u0437\u043d\u0430\u044f \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:56.998190+00:00
---

# Rodin 3D Generate - Эскизная генерация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Sketch/

Rodin

# Rodin 3D Generate - Эскизная генерация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел генерирует 3D-активы с использованием API Rodin.

Копировать страницуКопировать страницу

Этот узел генерирует 3D-активы с использованием API Rodin. Он принимает входные изображения и преобразует их в 3D-модели через внешний сервис. Узел обрабатывает весь процесс от создания задачи до загрузки конечных файлов 3D-модели.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`Изображения`| Входные изображения для преобразования в 3D-модели. Можно указать несколько изображений.| IMAGE| Да| -  
`Сид`| Значение случайного зерна для генерации (по умолчанию: 0). Установите 0 для случайного зерна.| INT| Нет| 0-65535  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`3D Model Path`| Путь к файлу сгенерированной 3D-модели (только для обратной совместимости)| STRING  
`GLB`| Сгенерированная 3D-модель в формате GLB| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Sketch/ru.md)

* * *

**Source fingerprint (SHA-256):** `d3bc71e6a44c11cbeff25351d561e99a7f09ed8ce3544d2968a873b6796512da`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Rodin3D_Sketch.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Rodin3D_Sketch)

[Rodin 3D Generate - Обычная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Regular)[Rodin 3D Generate - Сглаженная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Smooth)
