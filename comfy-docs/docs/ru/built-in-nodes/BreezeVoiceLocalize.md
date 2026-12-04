---
url: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceLocalize/
title: Breeze Voice Localize - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:07.415059+00:00
---

# Breeze Voice Localize - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceLocalize/

Audio

# Breeze Voice Localize - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт копию голоса, который естественно говорит на другом языке, вместо чтения на иностранном языке с исходным акцентом.

Копировать страницуКопировать страницу

Создаёт копию голоса, который естественно говорит на другом языке, вместо чтения на иностранном языке с исходным акцентом. Копия сохраняется в вашей учётной записи и возвращается вместе с аудиопревью.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`голос`| Голос Breeze для копирования.| BREEZE_VOICE| Да| -  
`язык`| Язык, на котором говорит новый голос. По умолчанию: `"English"`.| COMBO| Да| Доступно несколько вариантов  
`сид`| Управляет тем, будет ли узел запущен повторно; результаты недетерминированы независимо от seed. По умолчанию: 42.| INT| Нет| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voice`| Локализованная копия голоса, имя которой формируется из исходного голоса и языка.| BREEZE_VOICE  
`preview`| Аудиопревью локализованного голоса.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BreezeVoiceLocalize/ru.md)

* * *

**Source fingerprint (SHA-256):** `a997fbc3426669f6e5725c455f49f3e16d5e14806ea3fac26657459f63e99db1`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BreezeVoiceLocalize.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BreezeVoiceLocalize)

[Breeze Voice Design](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceDesign)[Breeze Voice Remix](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceRemix)
