---
url: https://docs.comfy.org/ru/built-in-nodes/Krea2ImageNode/
title: Krea 2 Image - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:32.317913+00:00
---

# Krea 2 Image - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Krea2ImageNode/

Krea

# Krea 2 Image - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Krea 2 Image генерирует изображения с использованием модели искусственного интеллекта Krea 2.

Копировать страницуКопировать страницу

## Обзор

Узел Krea 2 Image генерирует изображения с использованием модели искусственного интеллекта Krea 2. Он поддерживает два варианта модели: Medium для выразительных иллюстраций и Large для выразительного фотореализма. При необходимости вы можете добавить мудборд и до 10 референсов стиля изображения, чтобы влиять на сгенерированное изображение.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовый запрос для изображения.| STRING| Да| Н/Д  
`model`| Krea 2 Medium лучше всего подходит для выразительных иллюстраций; Krea 2 Large лучше всего подходит для выразительного фотореализма.| DICT| Да| См. ниже  
`seed`| Случайное зерно для воспроизводимости результатов (по умолчанию: 0).| INT| Да| от 0 до 2147483647  
  
Параметр `model` представляет собой словарь со следующими подпараметрами:

Подпараметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Выбирает вариант модели Krea 2.| STRING| Да| `"krea 2 medium"`  
`"krea 2 large"`  
`aspect_ratio`| Соотношение сторон для сгенерированного изображения.| STRING| Да| Н/Д  
`resolution`| Разрешение для сгенерированного изображения.| STRING| Да| Н/Д  
`creativity`| Управляет уровнем креативности генерации.| FLOAT| Да| Н/Д  
`moodboard_id`| UUID мудборда Krea для влияния на изображение. Должен быть действительным UUID.| STRING| Нет| Н/Д  
`moodboard_strength`| Сила влияния мудборда (по умолчанию: 0.35).| FLOAT| Нет| Н/Д  
`style_reference`| Список референсов стиля изображения. Каждый референс должен содержать `url` (STRING) и `strength` (FLOAT).| LIST| Нет| от 0 до 10 элементов  
  
**Ограничения:**

  * `moodboard_id` должен быть действительным UUID (например, `"123e4567-e89b-12d3-a456-426614174000"`). Скопируйте его с сайта Krea.
  * `style_reference` принимает максимум 10 референсов стиля изображения.
  * `prompt` должен содержать не менее 1 символа.



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Сгенерированное изображение в виде тензора.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Krea2ImageNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `6aeb2d935ef5df5699a19271c9ceb766892ef4b0e4f67bfa540bf12ffadf362d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Krea2ImageNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Krea2ImageNode)

[Виртуальная примерка Kling](https://docs.comfy.org/ru/built-in-nodes/KlingTryOnNode)[Krea 2 Style Reference](https://docs.comfy.org/ru/built-in-nodes/Krea2StyleReferenceNode)
