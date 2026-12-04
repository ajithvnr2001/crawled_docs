---
url: https://docs.comfy.org/ru/built-in-nodes/FishAudioSpeechToText/
title: \u0420\u0435\u0447\u044c \u0432 \u0442\u0435\u043a\u0441\u0442 Fish Audio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.685907+00:00
---

# Речь в текст Fish Audio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FishAudioSpeechToText/

Fish Audio

# Речь в текст Fish Audio - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел транскрибирует аудио в текст с помощью сервиса распознавания речи Fish Audio.

Копировать страницуКопировать страницу

Этот узел транскрибирует аудио в текст с помощью сервиса распознавания речи Fish Audio. Он автоматически определяет язык аудио и может дополнительно возвращать сегменты с временными метками на уровне слов в формате JSON.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`audio`| Аудио для транскрибирования.| AUDIO| Да| —  
`language`| Подсказка языка в формате ISO 639-1 (например, ‘en’, ‘zh’). Язык определяется автоматически в любом случае. По умолчанию: "" (пустая строка).| STRING| Нет| Любой код языка ISO 639-1, например `en`, `zh`; пустая строка для автоопределения  
`precise_timestamps`| Возвращать сегменты с временными метками на уровне слов. По умолчанию: false.| BOOLEAN| Нет| true или false  
  
Примечание: параметр `language` — это только подсказка; язык всегда автоматически определяется по аудио. Когда `precise_timestamps` имеет значение false (по умолчанию), временные метки на уровне слов не возвращаются; когда true — выходные сегменты включают временные метки на уровне слов.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`text`| Транскрибированный текст.| STRING  
`language_code`| Определённый для аудио код языка ISO 639-1.| STRING  
`segments_json`| Строка JSON, содержащая сегменты транскрипции. Включает временные метки на уровне слов, когда `precise_timestamps` включён.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FishAudioSpeechToText/ru.md)

* * *

**Source fingerprint (SHA-256):** `eaf1c9a9d2b90ec962a408615cc417b552864354c3f272144b8e239b23961920`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FishAudioSpeechToText.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FishAudioSpeechToText)

[Мгновенное клонирование голоса Fish Audio](https://docs.comfy.org/ru/built-in-nodes/FishAudioInstantVoiceClone)[Fish Audio: текст в речь](https://docs.comfy.org/ru/built-in-nodes/FishAudioTextToSpeech)
