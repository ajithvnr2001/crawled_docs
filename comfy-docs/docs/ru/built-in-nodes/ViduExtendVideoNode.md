---
url: https://docs.comfy.org/ru/built-in-nodes/ViduExtendVideoNode/
title: Vidu: \u0440\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u0438\u0435 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.367062+00:00
---

# Vidu: расширение видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ViduExtendVideoNode/

Vidu

# Vidu: расширение видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu Video Extension генерирует дополнительные кадры для увеличения длины существующего видео.

Копировать страницуКопировать страницу

Узел Vidu Video Extension генерирует дополнительные кадры для увеличения длины существующего видео. Он использует указанную ИИ-модель для создания продолжения на основе исходного видео и необязательного текстового промпта.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, используемая для расширения видео. При выборе модели отображаются её конкретные настройки длительности и разрешения.| DYNAMIC_COMBO| Да| `"viduq2-pro"`  
`"viduq2-turbo"`  
`video`| Исходное видео для расширения.| VIDEO| Да| -  
`prompt`| Необязательный текстовый промпт для расширенного видео (макс. 2000 символов; по умолчанию: пусто).| STRING| Да| -  
`seed`| Начальное значение (seed) для управления случайностью генерации (по умолчанию: 1).| INT| Да| 0 до 2147483647  
`end_frame`| Необязательное изображение, используемое в качестве целевого конечного кадра для расширения.| IMAGE| Нет| -  
  
### Входы viduq2-pro и viduq2-turbo

Эти настройки используются обеими моделями.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`duration`| Длительность расширенного видео в секундах (по умолчанию: 4). Эта настройка появляется после выбора модели.| INT| Да| 1 до 7  
`resolution`| Разрешение выходного видео. Эта настройка появляется после выбора модели.| COMBO| Да| `"720p"`  
`"1080p"`  
  
**Примечание:** Исходное `video` должно иметь длительность от 4 до 55 секунд. Если указан `end_frame`, его соотношение сторон должно быть в диапазоне от 1:4 до 4:1, а ширина и высота должны быть не менее 128 пикселей каждая.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Вновь сгенерированный видеофайл, содержащий расширенный видеоматериал.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViduExtendVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `bfa79dd1aee8a3e56d95fe7a899454b5c5f93679e098f59fc3bf58d93d290819`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ViduExtendVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ViduExtendVideoNode)

[Генерация видео по референсам Vidu Q4](https://docs.comfy.org/ru/built-in-nodes/Vidu4ReferenceVideoNode)[Vidu Image To Video Generation](https://docs.comfy.org/ru/built-in-nodes/ViduImageToVideoNode)
