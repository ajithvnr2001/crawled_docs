---
url: https://docs.comfy.org/ru/built-in-nodes/PixverseTextToVideoNode/
title: PixVerse: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:49.328601+00:00
---

# PixVerse: текст в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PixverseTextToVideoNode/

Pixverse

# PixVerse: текст в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт видео из текстового запроса с помощью API PixVerse.

Копировать страницуКопировать страницу

Создаёт видео из текстового запроса с помощью API PixVerse. Узел позволяет управлять форматом (соотношением сторон), качеством, длительностью и стилем движения видео, а также при необходимости применять сохранённый шаблон стиля. Он отправляет запрос, ожидает завершения генерации и возвращает готовое видео.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Запрос для генерации видео (по умолчанию: "")| STRING| Да| Должен содержать не менее 1 символа  
`aspect_ratio`| Соотношение сторон генерируемого видео| COMBO| Да| `"16:9"`  
`"9:16"`  
`"1:1"`  
`quality`| Настройка качества видео (по умолчанию: “540p”)| COMBO| Да| `"540p"`  
`"1080p"`  
`duration_seconds`| Длительность генерируемого видео в секундах| COMBO| Да| `"5"`  
`"10"`  
`motion_mode`| Стиль движения для генерации видео| COMBO| Да| `"normal"`  
`"fast"`  
`seed`| Начальное значение (seed) для генерации видео (по умолчанию: 0)| INT| Да| от 0 до 2147483647  
`negative_prompt`| Необязательное текстовое описание нежелательных элементов на изображении (по умолчанию: "")| STRING| Нет| -  
`pixverse_template`| Необязательный шаблон для влияния на стиль генерации, созданный узлом PixVerse Template| CUSTOM| Нет| -  
  
**Примечание:** `prompt` должен содержать не менее 1 символа. При выборе качества 1080p режим движения автоматически устанавливается на `normal`, а длительность ограничивается 5 секундами. Для любой длительности, отличной от 5 секунд, режим движения также автоматически устанавливается на `normal`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PixverseTextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `cb95579dc6c9afa17455b0216ec46571ad2c0455606cf3b9c725ca512c45f938`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PixverseTextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PixverseTextToVideoNode)

[Шаблон PixVerse](https://docs.comfy.org/ru/built-in-nodes/PixverseTemplateNode)[PixVerse Переходное Видео](https://docs.comfy.org/ru/built-in-nodes/PixverseTransitionVideoNode)
