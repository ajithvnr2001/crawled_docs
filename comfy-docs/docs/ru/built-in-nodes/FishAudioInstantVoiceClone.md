---
url: https://docs.comfy.org/ru/built-in-nodes/FishAudioInstantVoiceClone/
title: \u041c\u0433\u043d\u043e\u0432\u0435\u043d\u043d\u043e\u0435 \u043a\u043b\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0433\u043e\u043b\u043e\u0441\u0430 Fish Audio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:21.656238+00:00
---

# Мгновенное клонирование голоса Fish Audio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FishAudioInstantVoiceClone/

Fish Audio

# Мгновенное клонирование голоса Fish Audio - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт приватный клонированный голос из ваших аудиозаписей с помощью Fish Audio API.

Копировать страницуКопировать страницу

Этот узел создаёт приватный клонированный голос из ваших аудиозаписей с помощью Fish Audio API. Вы предоставляете один или несколько аудиосэмплов, и узел создаёт пользовательский голос, который можно сразу использовать для синтеза речи. Он принимает от 1 до 20 записей; рекомендуемая длина каждой — от 10 до 30 секунд, а общий лимит — 270 секунд.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`files`| Аудиозаписи для клонирования голоса. Это расширяемый вход: подключите один или несколько аудиоэлементов (например, `audio_1`, `audio_2`, …), чтобы предоставить образцы голоса.| AUDIO| Да| от 1 до 20 записей  
`enhance_audio_quality`| Улучшать качество эталонного аудио перед обучением (по умолчанию: True).| BOOLEAN| Да| True  
False  
  
**Примечание:** Суммарная длительность всех эталонных аудиозаписей должна быть менее 270 секунд. Если суммарная длительность достигнет или превысит 270 секунд, узел возвращает ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voice`| Только что созданный клонированный голос, идентифицируемый уникальным ID голоса, возвращаемым Fish Audio API. Этот голос можно использовать для синтеза речи.| FISHAUDIO_VOICE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FishAudioInstantVoiceClone/ru.md)

* * *

**Source fingerprint (SHA-256):** `6c4f011a4611a076b2488152591efeb61c029d6dfae2b079ba74689891c84803`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FishAudioInstantVoiceClone.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FishAudioInstantVoiceClone)

[ElevenLabs Voice Selector](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsVoiceSelector)[Речь в текст Fish Audio](https://docs.comfy.org/ru/built-in-nodes/FishAudioSpeechToText)
