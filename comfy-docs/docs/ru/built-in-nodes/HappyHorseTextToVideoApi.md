---
url: https://docs.comfy.org/ru/built-in-nodes/HappyHorseTextToVideoApi/
title: HappyHorse: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:25.296375+00:00
---

# HappyHorse: текст в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HappyHorseTextToVideoApi/

Wan

# HappyHorse: текст в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует видео на основе текстового промпта с использованием модели HappyHorse.

Копировать страницуКопировать страницу

Генерирует видео на основе текстового промпта с использованием модели HappyHorse. Этот узел отправляет ваш промпт и настройки в API HappyHorse, ожидает генерации видео, а затем загружает результат.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель HappyHorse, используемая для генерации, вместе с её подпараметрами. Выбор модели определяет, какие подпараметры доступны (см. разделы моделей ниже).| DYNAMIC_COMBO| Да| ”happyhorse-1.1-t2v"  
"happyhorse-1.0-t2v”  
`seed`| Сид, используемый для генерации. Использование одного и того же сида с одинаковыми входными данными даст один и тот же результат. (по умолчанию: 0).| INT| Да| от 0 до 2147483647  
`watermark`| Определяет, нужно ли добавлять к результату водяной знак, созданный ИИ. (по умолчанию: False).| BOOLEAN| Да| True / False  
  
### happyhorse-1.1-t2v Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Промпт, описывающий элементы и визуальные особенности. Поддерживает английский и китайский языки. (по умолчанию: "").| STRING| Да| -  
`resolution`| Разрешение выходного видео.| COMBO| Да| ”720P"  
"1080P”  
`ratio`| Соотношение сторон выходного видео.| COMBO| Да| ”16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4"  
"21:9"  
"9:21"  
"5:4"  
"4:5”  
`duration`| Длительность видео в секундах. (по умолчанию: 5, мин: 3, макс: 15, шаг: 1).| INT| Да| от 3 до 15  
  
### happyhorse-1.0-t2v Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Промпт, описывающий элементы и визуальные особенности. Поддерживает английский и китайский языки. (по умолчанию: "").| STRING| Да| -  
`resolution`| Разрешение выходного видео.| COMBO| Да| ”720P"  
"1080P”  
`ratio`| Соотношение сторон выходного видео.| COMBO| Да| ”16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4”  
`duration`| Длительность видео в секундах. (по умолчанию: 5, мин: 3, макс: 15, шаг: 1).| INT| Да| от 3 до 15  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| The generated video file.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HappyHorseTextToVideoApi/ru.md)

* * *

**Source fingerprint (SHA-256):** `b60cfc3ce4935d7eb36bb28f9bd268446c4df5b437e06278b7e6d91d349d0238`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HappyHorseTextToVideoApi.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HappyHorseTextToVideoApi)

[HappyHorse: референс в видео](https://docs.comfy.org/ru/built-in-nodes/HappyHorseReferenceVideoApi)[HappyHorse: редактирование видео](https://docs.comfy.org/ru/built-in-nodes/HappyHorseVideoEditApi)
