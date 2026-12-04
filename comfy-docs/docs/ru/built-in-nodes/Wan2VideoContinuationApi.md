---
url: https://docs.comfy.org/ru/built-in-nodes/Wan2VideoContinuationApi/
title: Wan 2.7 \u041f\u0440\u043e\u0434\u043e\u043b\u0436\u0435\u043d\u0438\u0435 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:21.278551+00:00
---

# Wan 2.7 Продолжение видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Wan2VideoContinuationApi/

Wan

# Wan 2.7 Продолжение видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Wan 2.7 Video Continuation генерирует новый видеофрагмент, который продолжает конец входного видеоклипа.

Копировать страницуКопировать страницу

Узел Wan 2.7 Video Continuation генерирует новый видеофрагмент, который продолжает конец входного видеоклипа. Он использует модель Wan 2.7 для синтеза продолжения на основе текстового промпта и при необходимости может направлять завершение к заданному целевому кадру.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель генерации видео для использования.| DYNAMIC_COMBO| Да| `"wan2.7-i2v"`  
`first_clip`| Входное видео для продолжения. Длительность: 2–10 секунд. Соотношение сторон выходного видео определяется этим видео.| VIDEO| Да| от 2 до 10 секунд  
`last_frame`| Изображение последнего кадра. Продолжение будет плавно переходить к этому кадру.| IMAGE| Нет| -  
`seed`| Сид для генерации. (по умолчанию: 0)| INT| Да| от 0 до 2147483647  
`prompt_extend`| Нужно ли улучшать промпт с помощью ИИ. (по умолчанию: True)| BOOLEAN| Да| -  
`watermark`| Нужно ли добавлять водяной знак, созданный ИИ, к результату. (по умолчанию: False)| BOOLEAN| Да| -  
  
### Входы wan2.7-i2v

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Промпт, описывающий элементы и визуальные особенности. Поддерживает английский и китайский языки. (по умолчанию: пустая строка)| STRING| Да| -  
`negative_prompt`| Негативный промпт, описывающий, чего следует избегать. (по умолчанию: пустая строка)| STRING| Да| -  
`resolution`| Разрешение выходного видео.| COMBO| Да| `"720P"`  
`"1080P"`  
`duration`| Общая длительность выходного видео в секундах. Модель генерирует продолжение для заполнения оставшегося времени после входного клипа. (по умолчанию: 5)| INT| Да| от 2 до 15  
  
**Примечание:** Входное видео `first_clip` должно иметь длительность от 2 до 10 секунд.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное продолжение видео.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Wan2VideoContinuationApi/ru.md)

* * *

**Source fingerprint (SHA-256):** `591e551676969bc1fedb5f820f6866512c132bb98ee8ef1766d1e0b389e2dc11`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Wan2VideoContinuationApi.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Wan2VideoContinuationApi)

[Wan 2.7 Текст в видео](https://docs.comfy.org/ru/built-in-nodes/Wan2TextToVideoApi)[Wan 2.7 Редактирование видео](https://docs.comfy.org/ru/built-in-nodes/Wan2VideoEditApi)
