---
url: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsInstantVoiceClone/
title: ElevenLabs Instant Voice Clone - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:18.368401+00:00
---

# ElevenLabs Instant Voice Clone - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsInstantVoiceClone/

Elevenlabs

# ElevenLabs Instant Voice Clone - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ElevenLabs Instant Voice Clone создаёт новую уникальную голосовую модель путём анализа от 1 до 8 аудиозаписей голоса человека.

Копировать страницуКопировать страницу

Узел ElevenLabs Instant Voice Clone создаёт новую уникальную голосовую модель путём анализа от 1 до 8 аудиозаписей голоса человека. Он отправляет эти образцы в API ElevenLabs, который обрабатывает их для создания клона голоса, который можно использовать для синтеза речи из текста.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`audio_*`| Аудиозаписи для клонирования голоса. Необходимо предоставить от 1 до 8 аудиофайлов.| AUDIO| Да| от 1 до 8 файлов  
`удалить_фоновый_шум`| Удаление фонового шума из голосовых образцов с помощью аудиоизоляции. (по умолчанию: False)| BOOLEAN| Нет| True / False  
  
**Примечание:** Необходимо предоставить как минимум один аудиофайл, и можно предоставить до восьми. Узел автоматически создаст входные слоты для добавляемых аудиофайлов.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`голос`| Уникальный идентификатор для вновь созданной клонированной голосовой модели. Этот выход можно подключить к другим узлам синтеза речи ElevenLabs.| ELEVENLABS_VOICE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ElevenLabsInstantVoiceClone/ru.md)

* * *

**Source fingerprint (SHA-256):** `297598e183df3ccddabc75d6903c5c69f10648adeea430e546f9c5f6df49bdb2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ElevenLabsInstantVoiceClone.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ElevenLabsInstantVoiceClone)

[ElevenLabs Voice Isolation](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsAudioIsolation)[ElevenLabs Speech to Speech](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsSpeechToSpeech)
