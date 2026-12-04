---
url: https://docs.comfy.org/ru/built-in-nodes/KlingFirstLastFrameNode/
title: Kling 3.0: \u0412\u0438\u0434\u0435\u043e \u043f\u043e \u043f\u0435\u0440\u0432\u043e\u043c\u0443 \u0438 \u043f\u043e\u0441\u043b\u0435\u0434\u043d\u0435\u043c\u0443 \u043a\u0430\u0434\u0440\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:31.047866+00:00
---

# Kling 3.0: Видео по первому и последнему кадру - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingFirstLastFrameNode/

Kling

# Kling 3.0: Видео по первому и последнему кадру - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел использует модель Kling 3.0 для генерации видео.

Копировать страницуКопировать страницу

Этот узел использует модель Kling 3.0 для генерации видео. Он создает видео на основе текстового промпта, заданной длительности и двух предоставленных изображений: начального кадра и конечного кадра. Узел также может генерировать сопутствующее аудио для видео.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель и настройки генерации. Выбор этой опции открывает вложенный параметр `resolution`.| DYNAMIC_COMBO| Да| `"kling-v3"`  
`prompt`| Текстовое описание, которое управляет генерацией видео. Должно содержать от 1 до 2500 символов.| STRING| Да| N/A  
`длительность`| Длительность видео в секундах (по умолчанию: 5).| INT| Да| 3 до 15  
`первый кадр`| Начальное изображение для видео. Должно быть не менее 300x300 пикселей и иметь соотношение сторон от 1:2.5 до 2.5:1.| IMAGE| Да| N/A  
`последний кадр`| Конечное изображение для видео. Должно быть не менее 300x300 пикселей и иметь соотношение сторон от 1:2.5 до 2.5:1.| IMAGE| Да| N/A  
`создать аудио`| Управляет генерацией аудио для видео (по умолчанию: True).| BOOLEAN| Да| N/A  
`seed`| Seed управляет тем, должен ли узел запускаться заново; результаты недетерминированы независимо от seed (по умолчанию: 0).| INT| Да| 0 до 2147483647  
  
### Входы Kling V3

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`resolution`| Разрешение для сгенерированного видео (по умолчанию: `"1080p"`).| COMBO| Да| `"4k"`  
`"1080p"`  
`"720p"`  
  
**Примечание:** Изображения `first_frame` и `end_frame` должны быть не менее 300x300 пикселей и иметь соотношение сторон от 1:2.5 до 2.5:1 для корректной работы узла. `prompt` должен содержать от 1 до 2500 символов. Опция `resolution` соответствует режиму генерации Kling: `"4k"`, `"1080p"` (pro) и `"720p"` (standard).

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingFirstLastFrameNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b71119c3267e2a74d2180e5182463c78828e892bfcf1eeb7c33a0f4d7019997f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingFirstLastFrameNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingFirstLastFrameNode)

[Kling Avatar 2.0](https://docs.comfy.org/ru/built-in-nodes/KlingAvatarNode)[Kling Image to Video](https://docs.comfy.org/ru/built-in-nodes/KlingImage2VideoNode)
