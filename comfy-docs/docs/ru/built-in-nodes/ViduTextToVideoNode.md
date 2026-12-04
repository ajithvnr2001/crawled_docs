---
url: https://docs.comfy.org/ru/built-in-nodes/ViduTextToVideoNode/
title: \u0413\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e Vidu \u0438\u0437 \u0442\u0435\u043a\u0441\u0442\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.886406+00:00
---

# Генерация видео Vidu из текста - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ViduTextToVideoNode/

Vidu

# Генерация видео Vidu из текста - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu Text To Video Generation создает видео на основе текстовых описаний.

Копировать страницуКопировать страницу

Узел Vidu Text To Video Generation создает видео на основе текстовых описаний. Он использует модель генерации видео Vidu для преобразования текстовых подсказок в видеоконтент с настраиваемыми параметрами длительности, соотношения сторон и визуального стиля.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Название модели| COMBO| Да| `viduq1`  
`prompt`| Текстовое описание для генерации видео| STRING| Да| -  
`duration`| Длительность выходного видео в секундах (по умолчанию: 5)| INT| Нет| 5-5  
`seed`| Сид для генерации видео (0 для случайного) (по умолчанию: 0)| INT| Нет| 0-2147483647  
`aspect_ratio`| Соотношение сторон выходного видео| COMBO| Нет| `16:9`  
`9:16`  
`1:1`  
`resolution`| Поддерживаемые значения могут различаться в зависимости от модели и длительности| COMBO| Нет| `1080p`  
`movement_amplitude`| Амплитуда движения объектов в кадре| COMBO| Нет| `auto`  
`small`  
`medium`  
`large`  
  
**Примечание:** Поле `prompt` является обязательным и не может быть пустым. Параметр `duration` в настоящее время фиксирован на значении 5 секунд.

## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное видео на основе текстовой подсказки| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViduTextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `0d331d3eab8a4af9c90831f3f8fd8ae34aa0c393142cb6f89404edc94024d95f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ViduTextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ViduTextToVideoNode)

[Генерация видео Vidu от начала до конца](https://docs.comfy.org/ru/built-in-nodes/ViduStartEndToVideoNode)[HappyHorse: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/HappyHorseImageToVideoApi)
