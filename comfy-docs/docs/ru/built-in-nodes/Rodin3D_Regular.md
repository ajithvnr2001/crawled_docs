---
url: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Regular/
title: Rodin 3D Generate - \u041e\u0431\u044b\u0447\u043d\u0430\u044f \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:57.043318+00:00
---

# Rodin 3D Generate - Обычная генерация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Regular/

Rodin

# Rodin 3D Generate - Обычная генерация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Rodin 3D Regular генерирует 3D-активы с помощью API Rodin.

Копировать страницуКопировать страницу

Узел Rodin 3D Regular генерирует 3D-активы с помощью API Rodin. Он принимает входные изображения и обрабатывает их через сервис Rodin для создания 3D-моделей. Узел управляет всем рабочим процессом: от создания задачи до загрузки готовых файлов 3D-моделей.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`Изображения`| Входные изображения, используемые для генерации 3D-модели. Можно указать несколько изображений.| IMAGE| Да| -  
`Сид`| Значение зерна случайной последовательности для воспроизводимых результатов.| INT| Нет| -  
`Тип_материала`| Тип материала, применяемого к 3D-модели.| STRING| Нет| -  
`Количество_полигонов`| Целевое количество полигонов для создаваемой 3D-модели. Этот параметр определяет уровень качества и сложность сетки.| STRING| Нет| -  
  
## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`3D Model Path`| Путь к файлу сгенерированной 3D-модели (сохранён для обратной совместимости).| STRING  
`GLB`| Сгенерированная 3D-модель в формате GLB.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Regular/ru.md)

* * *

**Source fingerprint (SHA-256):** `f937be3aa579baf4407434839e741141d6bd63c09b7e0bdc49a9e92a10d7a130`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Rodin3D_Regular.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Rodin3D_Regular)

[Rodin 3D Gen-2.5 — Текст в 3D](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Gen25_Text)[Rodin 3D Generate - Эскизная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Sketch)
