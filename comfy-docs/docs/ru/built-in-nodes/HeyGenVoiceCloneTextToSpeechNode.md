---
url: https://docs.comfy.org/ru/built-in-nodes/HeyGenVoiceCloneTextToSpeechNode/
title: HeyGen \u0413\u043e\u043b\u043e\u0441 1.0: \u043c\u0433\u043d\u043e\u0432\u0435\u043d\u043d\u043e\u0435 \u043a\u043b\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0433\u043e\u043b\u043e\u0441\u0430, \u0442\u0435\u043a\u0441\u0442 \u0432 \u0440\u0435\u0447\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:26.065587+00:00
---

# HeyGen Голос 1.0: мгновенное клонирование голоса, текст в речь - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HeyGenVoiceCloneTextToSpeechNode/

Audio

# HeyGen Голос 1.0: мгновенное клонирование голоса, текст в речь - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Клонируйте голос по записи одного диктора и озвучивайте текст этим голосом с помощью HeyGen Voice 1.0.

Копировать страницуКопировать страницу

Клонируйте голос по записи одного диктора и озвучивайте текст этим голосом с помощью HeyGen Voice 1.0. Узел загружает запись, синтезирует речь и возвращает её как аудио, поэтому один узел позволяет пройти путь от образца голоса до готовой речи. При выборе `model` отображаются относящиеся к ней параметры: `audio`, `text`, `language`, `expressiveness_boost`, `recording_language`, `similarity`, `remove_background_noise` и `seed`.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Используемая модель. `heygen-voice-1-turbo` работает быстрее и стоит дешевле (по умолчанию: `"heygen-voice-1"`).| DYNAMIC_COMBO| Да| `"heygen-voice-1"`  
`"heygen-voice-1-turbo"`  
`audio`| Запись одного диктора для клонирования. Используйте не менее 10 секунд чёткой речи; используются только первые 3 минуты.| AUDIO| Да| -  
`text`| Текст для озвучивания, до 5000 символов. Речь длительностью более примерно 12 минут завершается ошибкой, поэтому очень длинный китайский или японский текст следует разбивать на части (по умолчанию: пусто).| STRING| Да| от 1 до 5000 символов  
`language`| Язык текста. Указывайте его для близкородственных языков, таких как сербский или малайский, которые автоопределение может спутать (по умолчанию: `"auto"`).| COMBO| Да| `"auto"`  
Несколько языковых предустановок  
`expressiveness_boost`| Более высокие значения делают голос более выразительным; более низкие — ближе к исходному голосу (по умолчанию: 0.5).| FLOAT| Да| от 0.0 до 1.0 (шаг: 0.05)  
`recording_language`| Язык, на котором говорят в записи; ограничивает клонирование этим языком (по умолчанию: `"auto"`).| COMBO| Да| `"auto"`  
Несколько языковых предустановок  
`similarity`| Насколько точно голос соответствует записи (по умолчанию: `"max"`).| COMBO| Да| `"medium"`  
`"high"`  
`"extra_high"`  
`"max"`  
`remove_background_noise`| Очищать фоновый шум в записи перед клонированием (по умолчанию: True).| BOOLEAN| Да| `True`  
`False`  
`seed`| `seed` управляет тем, будет ли узел выполняться повторно; результаты недетерминированы независимо от `seed` (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
`text` должен содержать хотя бы один символ, а `audio` обязателен: запись нескольких дикторов или слишком шумная для клонирования запись даёт плохой голос. Указывайте `recording_language`, если язык образца неочевиден.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Текст, произнесённый клонированным голосом.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HeyGenVoiceCloneTextToSpeechNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `ea18e2abce687e106ed0b37eb7afd723fbe72a3b4d58124a143c00b66d2fe7c9`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HeyGenVoiceCloneTextToSpeechNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HeyGenVoiceCloneTextToSpeechNode)

[Sonilo Music 1.5](https://docs.comfy.org/ru/built-in-nodes/SoniloMusic15)[ByteDanceSeedAudio15](https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedAudio15)
