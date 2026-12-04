---
url: https://docs.comfy.org/ru/built-in-nodes/PikaSoundtrackNode/
title: Pika Soundtrack - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.879928+00:00
---

# Pika Soundtrack - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PikaSoundtrackNode/

Video

# Pika Soundtrack - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создает синхронизированную звуковую дорожку для видео с помощью Pika.

Копировать страницуКопировать страницу

Этот узел создает синхронизированную звуковую дорожку для видео с помощью Pika. Видеоряд и длительность сохраняются; заменяется только аудио. Опишите желаемое звуковое сопровождение или оставьте инструкцию пустой, чтобы звук был сформирован по изображению.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Клип, для которого нужно создать звуковую дорожку. До 10 минут.| VIDEO| Да| -  
`инструкция`| Каким должно быть аудио: звуковые эффекты, атмосферные звуки, музыка или стиль. Оставьте пустым, чтобы звук был сформирован по изображению. По умолчанию: "" (пустая строка).| STRING| Да| от 0 до 10000 символов  
`сид`| Сид для сэмплирования. По умолчанию: 42.| INT| Да| от 0 до 2147483647  
  
**Ограничения:**

  * Входное видео должно быть не длиннее 10 минут.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Входной клип с сгенерированной звуковой дорожкой вместо исходного аудио.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PikaSoundtrackNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `9820efec607ba52dbabe5e4fb0862240fb0f0215ce7e72914451823b7e75120b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PikaSoundtrackNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PikaSoundtrackNode)

[Видео Pika H3 Flex](https://docs.comfy.org/ru/built-in-nodes/PikaH3FlexVideoNode)[Дубляж VEED](https://docs.comfy.org/ru/built-in-nodes/VeedDubbingNode)
