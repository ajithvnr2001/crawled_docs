---
url: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToDialogue/
title: ElevenLabs \u0422\u0435\u043a\u0441\u0442 \u0432 \u0434\u0438\u0430\u043b\u043e\u0433 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:18.689549+00:00
---

# ElevenLabs Текст в диалог - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToDialogue/

Elevenlabs

# ElevenLabs Текст в диалог - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ElevenLabs Text to Dialogue генерирует многоголосый аудиодиалог из текста.

Копировать страницуКопировать страницу

Узел ElevenLabs Text to Dialogue генерирует многоголосый аудиодиалог из текста. Он позволяет создавать разговор, указывая разные текстовые реплики и отдельные голоса для каждого участника. Узел отправляет запрос диалога в API ElevenLabs и возвращает сгенерированное аудио.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`stability`| Стабильность голоса. Меньшие значения дают более широкий эмоциональный диапазон, более высокие значения создают более согласованную, но потенциально монотонную речь. (по умолчанию: 0.5)| FLOAT| Да| 0.0 - 1.0  
`apply_text_normalization`| Режим нормализации текста. ‘auto’ позволяет системе решить, ‘on’ всегда применяет нормализацию, ‘off’ пропускает её.| COMBO| Да| `"auto"`  
`"on"`  
`"off"`  
`model`| Модель для генерации диалога. (по умолчанию: `"eleven_v4"`)| COMBO| Да| `"eleven_v3"`  
`"eleven_v4"`  
`"eleven_v4_turbo"`  
`inputs`| Количество реплик диалога. Выбор числа создаёт соответствующее количество пар входов текста и голоса.| DYNAMIC_COMBO| Да| `"1"`  
`"2"`  
`"3"`  
`"4"`  
`"5"`  
`"6"`  
`"7"`  
`"8"`  
`"9"`  
`"10"`  
`language_code`| Код языка ISO 639-1 (например, ‘en’, ‘es’, ‘ja’). Оставьте пустым для автоматического определения. (по умолчанию: пусто)| STRING| Да| -  
`seed`| Seed для воспроизводимости. (по умолчанию: 1)| INT| Да| 0 - 4294967295  
`output_format`| Формат выходного аудио.| COMBO| Да| `"mp3_44100_192"`  
`"opus_48000_192"`  
  
### Входы реплик диалога

Общие для всех вариантов `inputs`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`text1` … `text10`| Текстовое содержимое для соответствующей реплики диалога. Узел создаёт одно поле `text` для каждой выбранной реплики диалога. Каждое значение текста должно содержать как минимум один символ.| STRING| Да| -  
`voice1` … `voice10`| Голос для соответствующей реплики диалога. Подключите от узла Voice Selector или Instant Voice Clone. Узел создаёт одно поле `voice` для каждой выбранной реплики диалога.| ELEVENLABS_VOICE| Да| -  
  
**Примечание:** Селектор `inputs` может создать до 10 реплик диалога. Каждая реплика требует как поле `text`, так и поле `voice`. Значение `text` не может быть пустым. Вход `voice` ожидает ID голоса, предоставленный совместимым узлом голоса ElevenLabs.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Сгенерированное многоголосое аудио диалога в выбранном формате вывода.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ElevenLabsTextToDialogue/ru.md)

* * *

**Source fingerprint (SHA-256):** `bff737be0c828990d7286de4372e995295a4716febd388d7cc02c2a9987a6c80`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ElevenLabsTextToDialogue.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ElevenLabsTextToDialogue)

[ElevenLabs Распознавание речи](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsSpeechToText)[ElevenLabs Текст в звуковые эффекты](https://docs.comfy.org/ru/built-in-nodes/ElevenLabsTextToSoundEffects)
