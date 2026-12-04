---
url: https://docs.comfy.org/ru/built-in-nodes/HappyHorseImageToVideoApi/
title: HappyHorse: \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:25.181912+00:00
---

# HappyHorse: изображение в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HappyHorseImageToVideoApi/

Wan

# HappyHorse: изображение в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел генерирует короткое видео из одного стартового изображения с помощью модели HappyHorse.

Копировать страницуКопировать страницу

Этот узел генерирует короткое видео из одного стартового изображения с помощью модели HappyHorse. Вы предоставляете изображение первого кадра и текстовый запрос, описывающий желаемое движение и сцену, а узел создает видео, которое продолжается с этого изображения.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель HappyHorse для генерации видео.| DYNAMIC_COMBO| Да| `"happyhorse-1.1-i2v"`  
`"happyhorse-1.0-i2v"`  
`first_frame`| Изображение первого кадра. Соотношение сторон выходного видео определяется этим изображением.| IMAGE| Да| мин. 300×300 px; соотношение 1:2.5–2.5:1  
`seed`| Сид для генерации. (по умолчанию: 0)| INT| Да| от 0 до 2147483647  
`watermark`| Добавлять ли AI-сгенерированный водяной знак к результату. (дополнительная опция; по умолчанию: False)| BOOLEAN| Да| True / False  
  
### Входы happyhorse-1.1-i2v и happyhorse-1.0-i2v

Обе версии модели используют одинаковый набор параметров.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`промпт`| Запрос, описывающий элементы и визуальные особенности. Поддерживает английский и китайский языки. (по умолчанию: "")| STRING| Нет| N/A  
`разрешение`| Разрешение выходного видео. (по умолчанию: “720P”)| COMBO| Да| `"720P"`  
`"1080P"`  
`длительность`| Длительность генерируемого видео в секундах. (по умолчанию: 5)| INT| Да| от 3 до 15  
  
Примечание: изображение `first_frame` должно быть не менее 300x300 пикселей, а его соотношение сторон должно быть от 1:2.5 до 2.5:1.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HappyHorseImageToVideoApi/ru.md)

* * *

**Source fingerprint (SHA-256):** `4bf6eece0d1b4104ce2d84e29b2c918a0a6ba782da1dd801b66cbfa1666d150b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HappyHorseImageToVideoApi.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HappyHorseImageToVideoApi)

[Генерация видео Vidu из текста](https://docs.comfy.org/ru/built-in-nodes/ViduTextToVideoNode)[HappyHorse: референс в видео](https://docs.comfy.org/ru/built-in-nodes/HappyHorseReferenceVideoApi)
