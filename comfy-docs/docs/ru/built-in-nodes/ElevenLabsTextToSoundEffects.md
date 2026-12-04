---
url: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToSoundEffects/
title: ElevenLabs \u0422\u0435\u043a\u0441\u0442 \u0432 \u0437\u0432\u0443\u043a\u043e\u0432\u044b\u0435 \u044d\u0444\u0444\u0435\u043a\u0442\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:18.631720+00:00
---

# ElevenLabs Текст в звуковые эффекты - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToSoundEffects/

Elevenlabs

# ElevenLabs Текст в звуковые эффекты - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ElevenLabs Text to Sound Effects генерирует звуковые эффекты на основе текстового описания.

Копировать страницуКопировать страницу

Узел ElevenLabs Text to Sound Effects генерирует звуковые эффекты на основе текстового описания. Он использует API ElevenLabs для создания звуковых эффектов по вашему запросу, позволяя контролировать длительность, зацикливание и степень соответствия звука тексту.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`model`| Модель для генерации звуковых эффектов. Доступны две модели: `eleven_sfx_v3` (по умолчанию) и `eleven_sfx_v2`.| DYNAMIC_COMBO| Да| `"eleven_sfx_v3"`  
`"eleven_sfx_v2"`  
`text`| Текстовое описание звукового эффекта для генерации. Пишите на английском, не более 450 символов; запросы на других языках часто читаются вслух вместо того, чтобы стать звуком. (по умолчанию: пусто)| STRING| Да| от 1 до 450 символов  
`output_format`| Формат аудиовыхода.| COMBO| Да| `"mp3_44100_192"`  
`"opus_48000_192"`  
  
### Входы eleven_sfx_v3 и eleven_sfx_v2

Эти параметры отображаются при выборе любой из двух моделей; обе используют одинаковые настройки.

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`duration`| Длительность генерируемого звука в секундах. (по умолчанию: 5.0)| FLOAT| Да| 0.5–30.0  
`loop`| Создать плавно зацикленный звуковой эффект. (по умолчанию: False)| BOOLEAN| Нет| True  
False  
`prompt_influence`| Насколько точно генерация следует подсказке. Более высокие значения делают звук более соответствующим тексту. (по умолчанию: 0.3)| FLOAT| Да| 0.0–1.0  
  
**Примечание:** Параметр `text` должен содержать от 1 до 450 символов; он проверяется перед отправкой запроса на генерацию звука.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Сгенерированный аудиофайл звукового эффекта.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ElevenLabsTextToSoundEffects/ru.md)

* * *

**Source fingerprint (SHA-256):** `bf7735aed642b2d795a18f7ca2631cab6856a2e0980f4c9e7a8699f08784177c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ElevenLabsTextToSoundEffects.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ElevenLabsTextToSoundEffects)

[ElevenLabs Текст в диалог](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToDialogue)[ElevenLabs Text to Speech](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToSpeech)
