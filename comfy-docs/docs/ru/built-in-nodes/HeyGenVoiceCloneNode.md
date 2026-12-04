---
url: https://docs.comfy.org/ru/built-in-nodes/HeyGenVoiceCloneNode/
title: HeyGen Voice 1.0 Instant Clone - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:26.007074+00:00
---

# HeyGen Voice 1.0 Instant Clone - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HeyGenVoiceCloneNode/

Audio

# HeyGen Voice 1.0 Instant Clone - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Клонируйте голос по записи одного диктора с помощью движка Voice 1.0 от HeyGen.

Копировать страницуКопировать страницу

Клонируйте голос по записи одного диктора с помощью движка Voice 1.0 от HeyGen. Узел загружает запись, создаёт мгновенный клон голоса, ждёт, пока HeyGen завершит обработку, и возвращает `voice_id`. Подключите полученный `voice_id` к узлу HeyGen Voice 1.0 Text to Speech или передайте как `custom_voice_id` в HeyGen Avatar Video и HeyGen Talking Photo. Создание клона бесплатно; оплата взимается за речь, которую вы генерируете с помощью этого голоса. **Примечание:** Этот узел помечен в исходном коде как устаревший. Используйте HeyGen Voice 1.0 Instant Clone Text to Speech, чтобы клонировать голос и озвучить текст в одном узле.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Запись одного диктора. Используйте не менее 10 секунд чёткой речи; используются только первые 3 минуты.| AUDIO| Да| N/A  
`язык`| Язык, на котором говорят в записи (по умолчанию: “auto”).| COMBO| Да| `"auto"`  
Несколько языковых пресетов  
`сходство`| Насколько точно голос повторяет запись (по умолчанию: “max”).| COMBO| Да| `"medium"`  
`"high"`  
`"extra_high"`  
`"max"`  
`remove_background_noise`| Очищать фоновый шум в записи перед клонированием (по умолчанию: True).| BOOLEAN| Да| True  
False  
`зерно`| Измените `seed`, чтобы повторно клонировать запись; каждый клон — немного другой голос (по умолчанию: 42).| INT| Да| 0 до 2147483647  
  
**Примечание:** Голос создаётся с именем “ComfyUI Voice” в вашей учётной записи HeyGen, а `voice_id` появляется на его выходе, поэтому подключите узел отображения текста, чтобы прочитать его. Оставляйте `language` в значении “auto”, кроме случаев, когда диктор говорит на языке, который легко спутать с близкородственным. Вход `seed` включает фиксированный элемент управления Control After Generate в интерфейсе, поэтому изменяйте его вручную, когда захотите создать ещё один клон.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voice_id`| Идентификатор клонированного голоса для повторного использования в узле HeyGen Voice 1.0 Text to Speech или в качестве `custom_voice_id`.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HeyGenVoiceCloneNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `a44924942311ca520e8d77d89119cb56c1b8030124ce608ae89efd72a0e2ad28`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HeyGenVoiceCloneNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HeyGenVoiceCloneNode)

[Выбор голоса Breeze](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceSelector)[HeyGen Voice 1.0 Text to Speech](https://docs.comfy.org/ru/built-in-nodes/HeyGenVoiceTextToSpeechNode)
