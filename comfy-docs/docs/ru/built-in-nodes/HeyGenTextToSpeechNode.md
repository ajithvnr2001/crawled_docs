---
url: https://docs.comfy.org/ru/built-in-nodes/HeyGenTextToSpeechNode/
title: HeyGen Text to Speech - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:26.689458+00:00
---

# HeyGen Text to Speech - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HeyGenTextToSpeechNode/

Heygen

# HeyGen Text to Speech - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует аудиоречь из текста с помощью TTS-движка Starfish от HeyGen.

Копировать страницуКопировать страницу

Генерирует аудиоречь из текста с помощью TTS-движка Starfish от HeyGen. Этот узел включает самые популярные голоса HeyGen на 17 языках.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`text`| Текст для синтеза (до 5000 символов). Сгенерированная речь должна быть длиной не менее 1 секунды.| STRING| Да| от 1 до 5000 символов  
`voice`| Используемый голос (отобран из самых популярных голосов HeyGen, совместимых со Starfish).| STRING| Да| Доступно несколько вариантов  
`custom_voice_id`| Необязательный идентификатор голоса HeyGen. При установке переопределяет выбранный выше голос. Голос должен поддерживать движок Starfish (по умолчанию: пусто).| STRING| Нет| Любой действительный идентификатор голоса HeyGen  
`speed`| Множитель скорости речи (по умолчанию: 1.0).| FLOAT| Нет| от 0.5 до 2.0 (шаг: 0.05)  
`ssml`| Обрабатывать текст как разметку SSML (для пауз, акцентов и управления произношением) (по умолчанию: False).| BOOLEAN| Нет| True / False  
`seed`| Не отправляется в HeyGen; измените его, чтобы принудительно перезапустить (по умолчанию: 42).| INT| Нет| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Синтезированное аудиоречи, сгенерированное из входного текста.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HeyGenTextToSpeechNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `82300626657db8ab16e96ae96b7dfe3291b77bf75efec35971dc772e5123cce7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HeyGenTextToSpeechNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HeyGenTextToSpeechNode)

[Выбор голоса Fish Audio](https://docs.comfy.org/ru/built-in-nodes/FishAudioVoiceSelector)[Sonilo: Текст в музыку](https://docs.comfy.org/ru/built-in-nodes/SoniloTextToMusic)
