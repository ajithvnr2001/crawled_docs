---
url: https://docs.comfy.org/ru/built-in-nodes/Veo3FirstLastFrameNode/
title: Google Veo 3: \u043e\u0442 \u043f\u0435\u0440\u0432\u043e\u0433\u043e \u0434\u043e \u043f\u043e\u0441\u043b\u0435\u0434\u043d\u0435\u0433\u043e \u043a\u0430\u0434\u0440\u0430 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.352618+00:00
---

# Google Veo 3: от первого до последнего кадра в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Veo3FirstLastFrameNode/

Veo

# Google Veo 3: от первого до последнего кадра в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Veo3FirstLastFrameNode использует модель Google Veo 3 для генерации видео на основе текстового запроса, с указанными первым и последним кадрами

Копировать страницуКопировать страницу

Узел Veo3FirstLastFrameNode использует модель Google Veo 3 для генерации видео на основе текстового запроса, с указанными первым и последним кадрами, которые определяют начало и конец видеопоследовательности.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовое описание видео (по умолчанию: пустая строка).| STRING| Да| Н/Д  
`negative_prompt`| Негативный текстовый запрос для указания того, чего следует избегать в видео (по умолчанию: пустая строка).| STRING| Нет| Н/Д  
`resolution`| Разрешение выходного видео.| COMBO| Да| `"720p"`  
`"1080p"`  
`"4k"`  
`aspect_ratio`| Соотношение сторон выходного видео (по умолчанию: “16:9”).| COMBO| Нет| `"16:9"`  
`"9:16"`  
`duration`| Длительность выходного видео в секундах (по умолчанию: 8).| INT| Нет| от 4 до 8  
`seed`| Зерно для генерации видео (по умолчанию: 0).| INT| Нет| от 0 до 4294967295  
`first_frame`| Начальный кадр видео.| IMAGE| Да| Н/Д  
`last_frame`| Конечный кадр видео.| IMAGE| Да| Н/Д  
`model`| Конкретная модель Veo 3 для использования при генерации (по умолчанию: “veo-3.1-generate”).| COMBO| Нет| `"veo-3.1-generate"`  
`"veo-3.1-fast-generate"`  
`"veo-3.1-lite"`  
`generate_audio`| Генерировать аудиодорожку для видео (по умолчанию: True).| BOOLEAN| Нет| Н/Д  
  
**Примечание:** Модель `veo-3.1-lite` не поддерживает разрешение 4K. Если вы выберете `veo-3.1-lite` и разрешение `4k`, возникнет ошибка.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Veo3FirstLastFrameNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b486b22e71a305172700760bb3eff256b0e571bba75e68f27e23a1e1a1319b5a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Veo3FirstLastFrameNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Veo3FirstLastFrameNode)

[Topaz Video Enhance](https://docs.comfy.org/ru/built-in-nodes/TopazVideoEnhanceV2)[Генерация видео Google Veo 3](https://docs.comfy.org/ru/built-in-nodes/Veo3VideoGenerationNode)
