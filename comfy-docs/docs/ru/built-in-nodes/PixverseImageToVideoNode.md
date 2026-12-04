---
url: https://docs.comfy.org/ru/built-in-nodes/PixverseImageToVideoNode/
title: PixVerse: \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:49.112212+00:00
---

# PixVerse: изображение в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PixverseImageToVideoNode/

Pixverse

# PixVerse: изображение в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует видео из неподвижного изображения и текстового промпта с помощью PixVerse.

Копировать страницуКопировать страницу

Генерирует видео из неподвижного изображения и текстового промпта с помощью PixVerse. Узел загружает входное изображение, применяет выбранные настройки качества, длительности и движения, а затем возвращает полученное видео после завершения генерации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для преобразования в видео| IMAGE| Да| -  
`промпт`| Промпт для генерации видео (по умолчанию: пустая строка)| STRING| Да| -  
`качество`| Настройка качества видео (по умолчанию: res_540p)| COMBO| Да| `res_540p`  
`res_1080p`  
`длительность_секунды`| Длительность сгенерированного видео в секундах| COMBO| Да| `dur_2`  
`dur_5`  
`dur_10`  
`режим движения`| Стиль движения, применяемый при генерации видео| COMBO| Да| `normal`  
`fast`  
`slow`  
`zoom_in`  
`zoom_out`  
`pan_left`  
`pan_right`  
`pan_up`  
`pan_down`  
`tilt_up`  
`tilt_down`  
`roll_clockwise`  
`roll_counterclockwise`  
`seed`| Начальное значение для генерации видео (по умолчанию: 0)| INT| Да| 0-2147483647  
`негативный промпт`| Необязательное текстовое описание нежелательных элементов на изображении (по умолчанию: пустая строка)| STRING| Нет| -  
`pixverse_template`| Необязательный шаблон для влияния на стиль генерации, созданный узлом PixVerse Template| CUSTOM| Нет| -  
  
**Примечание:** При использовании качества 1080p режим движения автоматически устанавливается на normal, а длительность ограничивается 5 секундами. Для длительности, отличной от 5 секунд, режим движения также автоматически устанавливается на normal.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное видео на основе входного изображения и параметров| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PixverseImageToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `93ea662a27159f55bf12e49ea230f0005813614ad07f5189d1fd61e7b937fd4b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PixverseImageToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PixverseImageToVideoNode)

[MiniMax: текст в видео](https://docs.comfy.org/ru/built-in-nodes/MinimaxTextToVideoNode)[Шаблон PixVerse](https://docs.comfy.org/ru/built-in-nodes/PixverseTemplateNode)
