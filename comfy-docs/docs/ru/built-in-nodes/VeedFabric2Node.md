---
url: https://docs.comfy.org/ru/built-in-nodes/VeedFabric2Node/
title: VEED Fabric 2.0 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:31.806872+00:00
---

# VEED Fabric 2.0 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VeedFabric2Node/

Video

# VEED Fabric 2.0 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Превращает статичное изображение и аудиодорожку речи в говорящее видео с синхронизацией губ с помощью VEED Fabric 2.0.

Копировать страницуКопировать страницу

Превращает статичное изображение и аудиодорожку речи в говорящее видео с синхронизацией губ с помощью VEED Fabric 2.0. Предназначено для длинных дублей продолжительностью до 5 минут; видео имеет ту же длину, что и аудио.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Изображение с хорошо видимым лицом. Видео имеет формат 16:9, 9:16, 1:1 или близкий к 3:2 либо 2:3; изображение обрезается до ближайшего из этих соотношений.| IMAGE| Да| -  
`audio`| Речь для синхронизации губ, от 1 до 300 секунд. Определяет длительность видео.| AUDIO| Да| от 1 до 300 секунд  
`resolution`| Выходное разрешение. По умолчанию: `"1080p"`.| COMBO| Да| `"720p"`  
`"1080p"`  
`"2k"`  
`seed`| Параметр `seed` определяет, следует ли повторно запускать узел; результаты недетерминированы независимо от значения `seed`. По умолчанию: 42.| INT| Да| от 0 до 2147483647  
  
**Ограничения и поведение:**

  * Аудиодорожка речи должна быть длительностью от 1 до 300 секунд; видео имеет ту же длину, что и аудио.
  * Изображение обрезается до ближайшего поддерживаемого соотношения сторон: 16:9, 9:16, 1:1, 3:2 или 2:3.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Говорящее видео: входное изображение анимировано в соответствии с аудиодорожкой речи.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedFabric2Node/ru.md)

* * *

**Source fingerprint (SHA-256):** `47a63f668e3a532db689874bd6e6b60c8ce62043cafdc5c77dff67d83faf509c`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VeedFabric2Node.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VeedFabric2Node)

[Recast Pro](https://docs.comfy.org/ru/built-in-nodes/RecastProNode)[Viggle Remake](https://docs.comfy.org/ru/built-in-nodes/ViggleRemakeNode)
