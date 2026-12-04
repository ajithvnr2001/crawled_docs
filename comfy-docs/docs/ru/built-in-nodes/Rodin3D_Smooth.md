---
url: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Smooth/
title: Rodin 3D Generate - \u0421\u0433\u043b\u0430\u0436\u0435\u043d\u043d\u0430\u044f \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:57.181057+00:00
---

# Rodin 3D Generate - Сглаженная генерация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Smooth/

Rodin

# Rodin 3D Generate - Сглаженная генерация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Rodin 3D Smooth создает 3D-активы с помощью API Rodin, обрабатывая входные изображения и преобразуя их в сглаженные 3D-модели.

Копировать страницуКопировать страницу

Узел Rodin 3D Smooth создает 3D-активы с помощью API Rodin, обрабатывая входные изображения и преобразуя их в сглаженные 3D-модели. Он принимает несколько изображений на вход и создает загружаемый файл 3D-модели. Узел автоматически обрабатывает весь процесс генерации, включая создание задачи, опрос статуса и загрузку файла.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`Изображения`| Входные изображения для генерации 3D-модели. Можно указать несколько изображений.| IMAGE| Да| -  
`Сид`| Значение случайного зерна для воспроизводимости генерации.| INT| Нет| -  
`Тип_материала`| Тип материала, применяемого к 3D-модели.| STRING| Нет| -  
`Количество_полигонов`| Целевое количество полигонов для создаваемой 3D-модели. Определяет качество сетки и уровень детализации.| STRING| Нет| -  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`3D Model Path`| Путь к файлу загруженной 3D-модели (только для обратной совместимости).| STRING  
`GLB`| Сгенерированная 3D-модель в формате GLB.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Smooth/ru.md)

* * *

**Source fingerprint (SHA-256):** `18783d4a3010234a3640d20c73cdd78e35a0eef7090bd433dba0fcc58e35ad3f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Rodin3D_Smooth.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Rodin3D_Smooth)

[Rodin 3D Generate - Эскизная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Sketch)[Hunyuan3D: 3D Part](https://docs.comfy.org/ru/built-in-nodes/Tencent3DPartNode)
