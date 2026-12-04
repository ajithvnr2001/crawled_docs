---
url: https://docs.comfy.org/ru/built-in-nodes/ViduReferenceVideoNode/
title: Vidu Reference To Video Generation - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.533434+00:00
---

# Vidu Reference To Video Generation - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ViduReferenceVideoNode/

Vidu

# Vidu Reference To Video Generation - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu Reference Video генерирует видео на основе нескольких эталонных изображений и текстового запроса.

Копировать страницуКопировать страницу

Узел Vidu Reference Video генерирует видео на основе нескольких эталонных изображений и текстового запроса. Он использует модели ИИ для создания согласованного видеоконтента на основе предоставленных изображений и описания. Узел поддерживает различные настройки видео, включая длительность, соотношение сторон, разрешение и управление движением.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Название модели для генерации видео (по умолчанию: “viduq1”)| COMBO| Да| `"viduq1"`  
`images`| Изображения, используемые в качестве эталонов для генерации видео с согласованными объектами (максимум 7 изображений)| IMAGE| Да| -  
`prompt`| Текстовое описание для генерации видео| STRING| Да| -  
`длительность`| Длительность выходного видео в секундах (по умолчанию: 5)| INT| Нет| 5-5  
`сид`| Зерно для генерации видео (0 для случайного) (по умолчанию: 0)| INT| Нет| 0-2147483647  
`соотношение сторон`| Соотношение сторон выходного видео (по умолчанию: “16:9”)| COMBO| Нет| `"16:9"`  
`"9:16"`  
`"1:1"`  
`разрешение`| Поддерживаемые значения могут различаться в зависимости от модели и длительности (по умолчанию: “1080p”)| COMBO| Нет| `"1080p"`  
`амплитуда движения`| Амплитуда движения объектов в кадре (по умолчанию: “auto”)| COMBO| Нет| `"auto"`  
`"small"`  
`"medium"`  
`"large"`  
  
**Ограничения:**

  * Поле `prompt` является обязательным и не может быть пустым
  * Допускается не более 7 эталонных изображений
  * Каждое изображение должно иметь соотношение сторон от 1:4 до 4:1
  * Каждое изображение должно иметь минимальные размеры 128x128 пикселей
  * Длительность фиксирована и составляет 5 секунд



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное видео на основе эталонных изображений и запроса| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViduReferenceVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `11a7de2f50658467f63d284ef6b95d91dcdd39b4e6e5cea3b8d2f2a5d63a3020`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ViduReferenceVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ViduReferenceVideoNode)

[Vidu: генерация видео с несколькими ключевыми кадрами](https://docs.comfy.org/ru/built-in-nodes/ViduMultiFrameVideoNode)[Генерация видео Vidu от начала до конца](https://docs.comfy.org/ru/built-in-nodes/ViduStartEndToVideoNode)
