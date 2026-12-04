---
url: https://docs.comfy.org/ru/built-in-nodes/Veo3VideoGenerationNode/
title: \u0413\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e Google Veo 3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.246066+00:00
---

# Генерация видео Google Veo 3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Veo3VideoGenerationNode/

Veo

# Генерация видео Google Veo 3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Generates videos from text prompts using Google’s Veo 3 API.

Копировать страницуКопировать страницу

Generates videos from text prompts using Google’s Veo 3 API. This node supports multiple Veo 3 models, including fast and lite variants, and allows you to specify video resolution, duration, and audio generation.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовое описание видео (по умолчанию: "")| STRING| Да| -  
`aspect_ratio`| Соотношение сторон выходного видео (по умолчанию: “16:9”)| COMBO| Да| ”16:9"  
"9:16”  
`разрешение`| Разрешение выходного видео. Разрешение 4K недоступно для модели veo-3.1-lite. (по умолчанию: “720p”)| COMBO| Нет| ”720p"  
"1080p"  
"4k”  
`negative_prompt`| Негативный текстовый запрос, указывающий, чего следует избегать в видео (по умолчанию: "")| STRING| Нет| -  
`duration_seconds`| Длительность выходного видео в секундах (по умолчанию: 8)| INT| Нет| 4 - 8 (шаг: 2)  
`enhance_prompt`| Этот параметр устарел и игнорируется. (по умолчанию: True)| BOOLEAN| Нет| -  
`person_generation`| Следует ли разрешить генерацию людей в видео (по умолчанию: “ALLOW”)| COMBO| Нет| ”ALLOW"  
"BLOCK”  
`seed`| Сид для генерации видео (0 для случайного значения) (по умолчанию: 0)| INT| Нет| 0 - 4294967295  
`image`| Необязательное эталонное изображение для управления генерацией видео| IMAGE| Нет| -  
`model`| Модель Veo 3 для генерации видео (по умолчанию: “veo-3.1-generate”)| COMBO| Нет| ”veo-3.1-generate"  
"veo-3.1-fast-generate"  
"veo-3.1-lite”  
`generate_audio`| Генерировать аудио для видео. Поддерживается всеми моделями Veo 3. (по умолчанию: False)| BOOLEAN| Нет| -  
  
**Примечание:** Параметр `enhance_prompt` устарел, и его значение игнорируется. Узел всегда улучшает запрос внутренне. Если выбрать разрешение “4k” с моделью veo-3.1-lite, узел выдаст ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Veo3VideoGenerationNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `5320736448ad854e2f93e08ccaa870e977e06497666cb305f314bc76ff917740`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Veo3VideoGenerationNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Veo3VideoGenerationNode)

[Google Veo 3: от первого до последнего кадра в видео](https://docs.comfy.org/ru/built-in-nodes/Veo3FirstLastFrameNode)[Vidu2: генерация видео из изображения](https://docs.comfy.org/ru/built-in-nodes/Vidu2ImageToVideoNode)
