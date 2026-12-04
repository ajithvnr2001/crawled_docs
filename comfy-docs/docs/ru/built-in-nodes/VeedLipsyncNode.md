---
url: https://docs.comfy.org/ru/built-in-nodes/VeedLipsyncNode/
title: VEED \u041b\u0438\u043f\u0441\u0438\u043d\u043a 2.0 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.139820+00:00
---

# VEED Липсинк 2.0 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VeedLipsyncNode/

Video

# VEED Липсинк 2.0 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Повторно синхронизируйте губы говорящего на видео с новой речевой дорожкой с помощью VEED Lipsync.

Копировать страницуКопировать страницу

Повторно синхронизируйте губы говорящего на видео с новой речевой дорожкой с помощью VEED Lipsync. Используйте это для дублирования клипа или замены его диалога, сохраняя исходный видеоматериал. Выходные данные сохраняют разрешение видео при 25 кадрах в секунду и имеют длительность, равную длительности аудио; на каждом видео должен быть один говорящий.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Используемая модель. При выборе модели отображаются параметры, специфичные для неё: `video`, `audio` и `seed`.| DYNAMIC_COMBO| Да| `"lipsync-2.0"`  
`video`| Видеоматериал с одним говорящим, обращённым лицом к камере. Если он короче аудио, воспроизведение идёт вперёд и назад, пока не закончится аудио.| VIDEO| Да| -  
`audio`| Новая речь длительностью до 600 секунд. Определяет длительность видео.| AUDIO| Да| До 600 секунд  
`seed`| Параметр `seed` управляет тем, следует ли повторно запускать узел; результаты недетерминированы независимо от `seed`. (по умолчанию: 42)| INT| Да| 0–2147483647  
  
Узел завершается с ошибкой, если речевая дорожка длиннее 600 секунд или если задание VEED завершается неудачно.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Видео с повторно синхронизированной речью: исходный видеоматериал, в котором движения губ согласованы с новой речью.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedLipsyncNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `1a1e854b6923b5bad0fd6f3a79e76c70231dee31a12e9cf0b22be6bdcc741168`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VeedLipsyncNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VeedLipsyncNode)

[VEED Fabric 1.0](https://docs.comfy.org/ru/built-in-nodes/VeedFabricNode)[VEED Удаление фона видео](https://docs.comfy.org/ru/built-in-nodes/VeedRemoveVideoBackgroundNode)
