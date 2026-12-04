---
url: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceClone/
title: \u041a\u043b\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0433\u043e\u043b\u043e\u0441\u0430 Breeze - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:07.797138+00:00
---

# Клонирование голоса Breeze - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceClone/

Audio

# Клонирование голоса Breeze - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт голос Breeze из записи одного диктора.

Копировать страницуКопировать страницу

Создаёт голос Breeze из записи одного диктора. Голос сохраняется в вашей учётной записи и возвращается в виде идентификатора голоса вместе с аудиопредпросмотром того, как он звучит.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Запись одного диктора длительностью не менее 3 секунд. Используются только первые 60 секунд.| AUDIO| Да| -  
`удалить фоновый шум`| Очищает запись перед клонированием. По умолчанию: false.| BOOLEAN| Нет| true  
false  
`сид`| Управляет тем, будет ли узел выполняться повторно; результаты недетерминированы независимо от значения seed. По умолчанию: 42.| INT| Нет| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voice`| Новый голос Breeze для Breeze Text to Speech.| BREEZE_VOICE  
`preview`| Аудиопредпросмотр клонированного голоса.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BreezeVoiceClone/ru.md)

* * *

**Source fingerprint (SHA-256):** `3c2e461a8e1a38bfa494a687f5b77a375e9e81c77964493181d7c622a682c56f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BreezeVoiceClone.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BreezeVoiceClone)

[Breeze: текст в речь](https://docs.comfy.org/ru/built-in-nodes/BreezeTextToSpeech)[Breeze Voice Design](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceDesign)
