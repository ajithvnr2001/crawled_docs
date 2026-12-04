---
url: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsVoiceSelector/
title: ElevenLabs Voice Selector - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:18.873684+00:00
---

# ElevenLabs Voice Selector - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsVoiceSelector/

Elevenlabs

# ElevenLabs Voice Selector - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ElevenLabs Voice Selector позволяет выбрать конкретный голос из предопределенного списка голосов для синтеза речи ElevenLabs.

Копировать страницуКопировать страницу

Узел ElevenLabs Voice Selector позволяет выбрать конкретный голос из предопределенного списка голосов для синтеза речи ElevenLabs. Он принимает название голоса на входе и выводит соответствующий идентификатор голоса, необходимый для генерации аудио. Этот узел упрощает процесс выбора совместимого голоса для использования с другими аудиоузлами ElevenLabs.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`voice`| Выберите голос из предопределенного списка голосов ElevenLabs.| STRING| Да| `"Adam"`  
`"Antoni"`  
`"Arnold"`  
`"Bella"`  
`"Domi"`  
`"Elli"`  
`"Josh"`  
`"Rachel"`  
`"Sam"`  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`voice`| Уникальный идентификатор выбранного голоса ElevenLabs, который можно передать другим узлам для генерации речи из текста.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ElevenLabsVoiceSelector/ru.md)

* * *

**Source fingerprint (SHA-256):** `b87f5b2b8accca87d0593ab1f4bcfccaa84b393ddb3fd9121758a87871592cee`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ElevenLabsVoiceSelector.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ElevenLabsVoiceSelector)

[ElevenLabs Text to Speech](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToSpeech)[Мгновенное клонирование голоса Fish Audio](https://docs.comfy.org/ru/built-in-nodes/FishAudioInstantVoiceClone)
