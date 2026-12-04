---
url: https://docs.comfy.org/ru/built-in-nodes/KlingImageToVideoWithAudio/
title: Kling: \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 (\u043f\u0435\u0440\u0432\u044b\u0439 \u043a\u0430\u0434\u0440) \u0432 \u0432\u0438\u0434\u0435\u043e \u0441 \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:31.289010+00:00
---

# Kling: изображение (первый кадр) в видео с аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingImageToVideoWithAudio/

Kling

# Kling: изображение (первый кадр) в видео с аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

The Kling Image(First Frame) to Video with Audio node uses the Kling AI model to generate a short video from a single starting image and a text prompt.

Копировать страницуКопировать страницу

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_name`| Конкретная версия модели Kling AI, используемая для генерации видео.| COMBO| Да| `"kling-v2-6"`  
`стартовый_кадр`| Изображение, которое будет служить первым кадром создаваемого видео. Изображение должно быть не менее 300x300 пикселей и иметь соотношение сторон от 1:2,5 до 2,5:1.| IMAGE| Да| -  
`промпт`| Положительный текстовый запрос. Описывает желаемое содержимое видео. Длина запроса должна составлять от 1 до 2500 символов.| STRING| Да| -  
`режим`| Режим работы для генерации видео.| COMBO| Да| `"pro"`  
`длительность`| Продолжительность создаваемого видео в секундах.| COMBO| Да| `5`  
`10`  
`создать_аудио`| При включении узел генерирует аудиосопровождение для видео. При отключении видео будет без звука. (по умолчанию: True)| BOOLEAN| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Созданный видеофайл, который может содержать аудиодорожку в зависимости от значения входа `создать_аудио`.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingImageToVideoWithAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `f161eedbc5d780805e3d0ca32b6be94cc78afcd2749e065c032ea20991b782fc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingImageToVideoWithAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingImageToVideoWithAudio)

[Kling Image to Video](https://docs.comfy.org/ru/built-in-nodes/KlingImage2VideoNode)[Kling синхронизация губ в видео с аудио](https://docs.comfy.org/ru/built-in-nodes/KlingLipSyncAudioToVideoNode)
