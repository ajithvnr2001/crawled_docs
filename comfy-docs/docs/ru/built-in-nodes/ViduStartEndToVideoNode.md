---
url: https://docs.comfy.org/ru/built-in-nodes/ViduStartEndToVideoNode/
title: \u0413\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e Vidu \u043e\u0442 \u043d\u0430\u0447\u0430\u043b\u0430 \u0434\u043e \u043a\u043e\u043d\u0446\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.701463+00:00
---

# Генерация видео Vidu от начала до конца - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ViduStartEndToVideoNode/

Vidu

# Генерация видео Vidu от начала до конца - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu Start End To Video Generation создает видео путем генерации кадров между начальным и конечным кадрами.

Копировать страницуКопировать страницу

Узел Vidu Start End To Video Generation создает видео путем генерации кадров между начальным и конечным кадрами. Он использует текстовый запрос для управления процессом генерации видео и поддерживает различные видеомодели с разными настройками разрешения и движения. Узел проверяет, что начальный и конечный кадры имеют совместимые соотношения сторон перед обработкой.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Название модели| COMBO| Да| `"viduq1"`  
`первый кадр`| Начальный кадр| IMAGE| Да| -  
`конечный кадр`| Конечный кадр| IMAGE| Да| -  
`описание`| Текстовое описание для генерации видео| STRING| Нет| -  
`длительность`| Длительность выходного видео в секундах (по умолчанию: 5, фиксировано на 5 секундах)| INT| Нет| 5-5  
`сид`| Сид для генерации видео (0 для случайного) (по умолчанию: 0)| INT| Нет| 0-2147483647  
`разрешение`| Поддерживаемые значения могут различаться в зависимости от модели и длительности (по умолчанию: “1080p”)| COMBO| Нет| `"1080p"`  
`амплитуда движения`| Амплитуда движения объектов в кадре (по умолчанию: “auto”)| COMBO| Нет| `"auto"`  
`"small"`  
`"medium"`  
`"large"`  
  
**Примечание:** Начальный и конечный кадры должны иметь совместимые соотношения сторон (проверяется с допуском соотношения min_rel=0.8, max_rel=1.25).

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViduStartEndToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `d859d67b3ff73977b95e3903b461509f933f9652fedc016e1cd362f6bef1b8dc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ViduStartEndToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ViduStartEndToVideoNode)

[Vidu Reference To Video Generation](https://docs.comfy.org/ru/built-in-nodes/ViduReferenceVideoNode)[Генерация видео Vidu из текста](https://docs.comfy.org/ru/built-in-nodes/ViduTextToVideoNode)
