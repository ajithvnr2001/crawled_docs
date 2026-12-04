---
url: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceSelector/
title: \u0412\u044b\u0431\u043e\u0440 \u0433\u043e\u043b\u043e\u0441\u0430 Breeze - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:07.513042+00:00
---

# Выбор голоса Breeze - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceSelector/

Audio

# Выбор голоса Breeze - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Выбирает представленный голос Breeze или любой идентификатор голоса Breeze и передаёт его в Breeze Text to Speech.

Копировать страницуКопировать страницу

Выбирает представленный голос Breeze или любой идентификатор голоса Breeze и передаёт его в Breeze Text to Speech. Узел только разрешает идентификатор и не выполняет вызов API.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`язык`| Языковая группа представленных голосов или `custom` для ввода идентификатора. По умолчанию: `"English"`.| DYNAMIC_COMBO| Да| `"English"`  
`"Chinese"`  
`"Japanese"`  
`"custom"`  
  
### Входы для языков “English”, “Chinese” и “Japanese”

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`voice`| Представленный голос на этом языке.| COMBO| Да| Доступно несколько вариантов  
  
### Входы для языка “custom”

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`voice_id`| Любой идентификатор голоса Breeze, например голос, созданный другими узлами Breeze. Только буквы, цифры, `_` и `-`. По умолчанию: пусто.| STRING| Да| Идентификатор голоса Breeze  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voice`| Выбранный голос Breeze.| BREEZE_VOICE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BreezeVoiceSelector/ru.md)

* * *

**Source fingerprint (SHA-256):** `0bded8f1b6ec92abaec514ed843b3c138d804e3736758f5df3a2faf52e89a8b0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BreezeVoiceSelector.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BreezeVoiceSelector)

[Breeze Voice Remix](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceRemix)[HeyGen Voice 1.0 Instant Clone](https://docs.comfy.org/ru/built-in-nodes/HeyGenVoiceCloneNode)
