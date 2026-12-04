---
url: https://docs.comfy.org/ru/built-in-nodes/BreezeTextToSpeech/
title: Breeze: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0440\u0435\u0447\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:07.368835+00:00
---

# Breeze: текст в речь - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BreezeTextToSpeech/

Audio

# Breeze: текст в речь - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Преобразует текст в речь с помощью Breeze TTS 2.

Копировать страницуКопировать страницу

Преобразует текст в речь с помощью Breeze TTS 2. Выберите голос Breeze, укажите язык текста и при необходимости задайте, как должна исполняться реплика. Для английского и китайского можно использовать любую из моделей Breeze TTS 2; для всех остальных языков используется Breeze TTS 2 Multilingual.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`голос`| Голос Breeze для озвучивания, выбранный в Breeze Voice Selector или в одном из узлов создания голоса Breeze.| BREEZE_VOICE| Да| -  
`текст`| Текст для озвучивания, от 1 до 1000 символов. Аудиотеги, такие как `(laughs)` или `(sighs)`, воспроизводятся, а не читаются вслух. По умолчанию: пусто.| STRING| Да| от 1 до 1000 символов  
`язык`| Язык текста. Для английского и китайского можно использовать любую из моделей; для других языков используется Breeze TTS 2 Multilingual. Голос лучше всего звучит на своём языке, поэтому для другого языка используйте копию, созданную с помощью Breeze Voice Localize.| DYNAMIC_COMBO| Да| Доступно несколько вариантов  
`подача`| Как исполняется реплика: `neutral` сохраняет голос как есть, `directed` следует письменным инструкциям. По умолчанию: `"neutral"`.| DYNAMIC_COMBO| Да| `"neutral"`  
`"directed"`  
`скорость`| Множитель темпа, не изменяющий высоту тона. По умолчанию: 1.0.| FLOAT| Нет| от 0.5 до 2.0 (шаг: 0.05)  
`seed`| Управляет повторным запуском узла; результаты недетерминированы независимо от значения seed. По умолчанию: 42.| INT| Нет| от 0 до 2147483647  
  
### Входы для языка “English” и “Chinese”

Появляются только когда `language` имеет значение English или Chinese.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| `Breeze TTS 2` или `Breeze TTS 2 Multilingual`. По умолчанию: `"Breeze TTS 2"`.| COMBO| Да| `"Breeze TTS 2"`  
`"Breeze TTS 2 Multilingual"`  
  
### Входы для режима delivery “neutral”

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`speaker_boost`| Сохраняет голос ближе к его исходному звучанию. По умолчанию: false.| BOOLEAN| Нет| true  
false  
  
### Входы для режима delivery “directed”

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`instructions`| Как исполнять текст; записывается на том же языке, что и текст. По умолчанию: пусто.| STRING| Нет| Многострочный текст  
`strength`| Насколько строго голос следует инструкциям. По умолчанию: 4.0.| FLOAT| Нет| от 1.0 до 10.0 (шаг: 0.1)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Сгенерированная речь в виде WAV-аудио.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BreezeTextToSpeech/ru.md)

* * *

**Source fingerprint (SHA-256):** `e5e5201e8c951a878ef9e764db31e494285ddded6ec66d8e818ec132342bbe5c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BreezeTextToSpeech.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BreezeTextToSpeech)

[Sonilo: Видео в музыку](https://docs.comfy.org/ru/built-in-nodes/SoniloVideoToMusic)[Клонирование голоса Breeze](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceClone)
