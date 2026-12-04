---
url: https://docs.comfy.org/ru/built-in-nodes/KlingOmniProVideoToVideoNode/
title: Kling Omni Video to Video (Pro) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:31.791171+00:00
---

# Kling Omni Video to Video (Pro) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingOmniProVideoToVideoNode/

Kling

# Kling Omni Video to Video (Pro) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел использует модель Kling AI для генерации нового видео на основе входного видео и необязательных эталонных изображений.

Копировать страницуКопировать страницу

Этот узел использует модель Kling AI для генерации нового видео на основе входного видео и необязательных эталонных изображений. Вы задаёте текстовую подсказку с описанием желаемого содержимого, и узел преобразует эталонное видео соответствующим образом. Он также может использовать до четырёх дополнительных эталонных изображений для управления стилем и содержимым результата.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_name`| Конкретная модель Kling для генерации видео (по умолчанию: “kling-v3-omni”).| COMBO| Да| `"kling-v3-omni"`  
`"kling-video-o1"`  
`prompt`| Текстовая подсказка, описывающая содержимое видео. Может включать как положительные, так и отрицательные описания.| STRING| Да| N/A  
`aspect_ratio`| Желаемое соотношение сторон генерируемого видео.| COMBO| Да| `"16:9"`  
`"9:16"`  
`"1:1"`  
`duration`| Длительность генерируемого видео в секундах (по умолчанию: 3).| INT| Да| 3 до 10  
`reference_video`| Видео, используемое в качестве эталона.| VIDEO| Да| N/A  
`keep_original_sound`| Определяет, сохраняется ли звук из эталонного видео в выходном видео (по умолчанию: True).| BOOLEAN| Да| N/A  
`reference_images`| До 4 дополнительных эталонных изображений.| IMAGE| Нет| N/A  
`resolution`| Разрешение генерируемого видео (по умолчанию: “1080p”).| COMBO| Нет| `"1080p"`  
`"720p"`  
`seed`| Определяет, должен ли узел выполняться повторно; результаты недетерминированы независимо от seed (по умолчанию: 0).| INT| Нет| 0 до 2147483647  
  
**Ограничения параметров:**

  * Значение `prompt` должно содержать от 1 до 2500 символов.
  * Длительность `reference_video` должна составлять от 3.0 до 10.05 секунды.
  * Размеры `reference_video` должны быть от 720x720 до 2160x2160 пикселей.
  * Можно указать не более 4 `reference_images`. Каждое изображение должно быть не меньше 300x300 пикселей и иметь соотношение сторон от 1:2.5 до 2.5:1.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Новое сгенерированное видео.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingOmniProVideoToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `3dc2e3d153ddd9e6da705b764c51b4a859d66464b893fdebb0689d2ad5e870c7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingOmniProVideoToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingOmniProVideoToVideoNode)

[Kling Omni Текст в Видео (Pro)](https://docs.comfy.org/ru/built-in-nodes/KlingOmniProTextToVideoNode)[Kling: Кадры начала и конца в видео](https://docs.comfy.org/ru/built-in-nodes/KlingStartEndFrameNode)
