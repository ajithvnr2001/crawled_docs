---
url: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Gen2/
title: Rodin 3D Generate - Gen-2 \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:56.738749+00:00
---

# Rodin 3D Generate - Gen-2 генерация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Gen2/

Rodin

# Rodin 3D Generate - Gen-2 генерация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Rodin3DGen2 генерирует 3D-активы с использованием API Rodin.

Копировать страницуКопировать страницу

Узел Rodin3D_Gen2 генерирует 3D-активы с использованием API Rodin. Он принимает входные изображения и преобразует их в 3D-модели с различными типами материалов и количеством полигонов. Узел автоматически обрабатывает весь процесс генерации, включая создание задачи, опрос статуса и загрузку файлов.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`Изображения`| Входные изображения для генерации 3D-модели| IMAGE| Да| -  
`Сид`| Случайное начальное значение для генерации (по умолчанию: 0)| INT| Нет| 0-65535  
`Тип_материала`| Тип материала, применяемого к 3D-модели (по умолчанию: “PBR”)| COMBO| Нет| ”PBR"  
"Shaded”  
`Количество_полигонов`| Целевое количество полигонов для создаваемой 3D-модели (по умолчанию: “500K-Triangle”)| COMBO| Нет| ”4K-Quad"  
"8K-Quad"  
"18K-Quad"  
"50K-Quad"  
"2K-Triangle"  
"20K-Triangle"  
"150K-Triangle"  
"500K-Triangle”  
`TAPose`| Применять ли обработку TAPose (по умолчанию: False)| BOOLEAN| Нет| -  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`3D Model Path`| Путь к файлу сгенерированной 3D-модели (для обратной совместимости)| STRING  
`GLB`| Сгенерированная 3D-модель в формате GLB| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Gen2/ru.md)

* * *

**Source fingerprint (SHA-256):** `940712a9a40f4cb07050f3ed7ac502469b30bd364f86bb42b9dd8bf63eb912a2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Rodin3D_Gen2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Rodin3D_Gen2)

[Rodin 3D Generate - Детальная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Detail)[Rodin 3D Gen-2.5 - Изображение в 3D](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Gen25_Image)
