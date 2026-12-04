---
url: https://docs.comfy.org/ru/built-in-nodes/KlingImage2VideoNode/
title: Kling Image to Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:30.779768+00:00
---

# Kling Image to Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingImage2VideoNode/

Kling

# Kling Image to Video - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Kling Image to Video создает короткое видео, используя начальное изображение в качестве первого кадра.

Копировать страницуКопировать страницу

Узел Kling Image to Video создает короткое видео, используя начальное изображение в качестве первого кадра. Он объединяет изображение с текстовыми запросами и настройками генерации, а затем возвращает полученное видео вместе с его идентификатором и длительностью.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`start_frame`| Эталонное изображение, используемое для генерации видео. Изображение должно быть не менее 300x300 пикселей и иметь соотношение сторон от 1:2.5 до 2.5:1.| IMAGE| Да| -  
`prompt`| Положительный текстовый запрос. Не должен быть пустым. Максимум 500 символов.| STRING| Да| -  
`negative_prompt`| Отрицательный текстовый запрос. Максимум 500 символов. Оставьте пустым, если не используется.| STRING| Да| -  
`model_name`| Модель, используемая для генерации видео (по умолчанию: `"kling-v2-5-turbo"`).| COMBO| Да| `"kling-v2-5-turbo"`  
`cfg_scale`| Управляет тем, насколько точно видео следует запросу. Более высокие значения означают более сильное соответствие (по умолчанию: 0.8).| FLOAT| Да| 0.0 до 1.0  
`mode`| Режим генерации (по умолчанию: `"pro"`).| COMBO| Да| `"pro"`  
`aspect_ratio`| Соотношение сторон генерируемого видео (по умолчанию: `"16:9"`).| COMBO| Да| `"16:9"`  
`"9:16"`  
`"1:1"`  
`duration`| Длительность генерируемого видео в секундах (по умолчанию: `"5"`).| COMBO| Да| `"5"`  
`"10"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеовыход.| VIDEO  
`video_id`| Уникальный идентификатор сгенерированного видео.| STRING  
`duration`| Информация о длительности сгенерированного видео.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingImage2VideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `f4a461819bc05f92d867bddcc78a66ad7beaa10707ef8cae3e7eb9e6f72c890a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingImage2VideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingImage2VideoNode)

[Kling 3.0: Видео по первому и последнему кадру](https://docs.comfy.org/ru/built-in-nodes/KlingFirstLastFrameNode)[Kling: изображение (первый кадр) в видео с аудио](https://docs.comfy.org/ru/built-in-nodes/KlingImageToVideoWithAudio)
