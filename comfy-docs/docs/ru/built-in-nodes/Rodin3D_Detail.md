---
url: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Detail/
title: Rodin 3D Generate - \u0414\u0435\u0442\u0430\u043b\u044c\u043d\u0430\u044f \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:56.638734+00:00
---

# Rodin 3D Generate - Детальная генерация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Detail/

Rodin

# Rodin 3D Generate - Детальная генерация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Rodin 3D Detail генерирует детализированные 3D-активы с использованием API Rodin.

Копировать страницуКопировать страницу

Узел Rodin 3D Detail генерирует детализированные 3D-активы с использованием API Rodin. Он принимает входные изображения и обрабатывает их через сервис Rodin для создания высококачественных 3D-моделей с детальной геометрией и материалами. Узел управляет всем рабочим процессом: от создания задачи до загрузки готового файла 3D-модели.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`Изображения`| Входные изображения, используемые для генерации 3D-модели. Можно указать несколько изображений.| IMAGE| Да| -  
`Сид`| Значение случайного зерна для воспроизводимых результатов| INT| Нет| -  
`Тип_материала`| Тип материала, применяемого к 3D-модели| STRING| Нет| -  
`Количество_полигонов`| Целевое количество полигонов для создаваемой 3D-модели. Определяет уровень детализации сетки.| STRING| Нет| -  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`3D Model Path`| Путь к файлу сгенерированной 3D-модели (только для обратной совместимости)| STRING  
`GLB`| Сгенерированная 3D-модель в формате GLB| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Detail/ru.md)

* * *

**Source fingerprint (SHA-256):** `ed9ed2c8a55ca80d18da88ee2703c66057a09beeac7163fc270d81a492417b0a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Rodin3D_Detail.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Rodin3D_Detail)

[Meshy: Модель текстуры](https://docs.comfy.org/ru/built-in-nodes/MeshyTextureNode)[Rodin 3D Generate - Gen-2 генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Gen2)
