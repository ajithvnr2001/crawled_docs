---
url: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceDesign/
title: Breeze Voice Design - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:07.072312+00:00
---

# Breeze Voice Design - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceDesign/

Audio

# Breeze Voice Design - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создает новый голос Breeze по письменному описанию.

Копировать страницуКопировать страницу

Создает новый голос Breeze по письменному описанию. Укажите описание голоса и фразу, которую он должен произнести; голос создается на основе этого превью и сохраняется в вашей учетной записи.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`описание`| Описание голоса от 3 до 500 символов: возраст, пол, акцент, тон, темп. По умолчанию: пусто.| STRING| Да| от 3 до 500 символов  
`текст предпросмотра`| Фраза, которую новый голос произносит в превью, до 500 символов. Напишите её на выбранном языке, поскольку голос создается на основе этого превью. По умолчанию: пусто.| STRING| Да| от 1 до 500 символов  
`язык`| Язык текста превью. Английский и китайский могут использовать любую модель; другие языки используют Breeze TTS 2 Multilingual.| DYNAMIC_COMBO| Да| Доступно несколько вариантов  
`сила`| Насколько точно голос следует описанию. По умолчанию: 4.0.| FLOAT| Нет| от 1.0 до 10.0 (шаг 0.1)  
`сид`| Управляет повторным выполнением узла; результаты недетерминированы независимо от seed. По умолчанию: 42.| INT| Нет| от 0 до 2147483647  
  
### Входы для языка “English” и “Chinese”

Эти параметры появляются только когда `language` имеет значение English или Chinese.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| `Breeze TTS 2` или `Breeze TTS 2 Multilingual`. По умолчанию: `"Breeze TTS 2"`.| COMBO| Да| `"Breeze TTS 2"`  
`"Breeze TTS 2 Multilingual"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voice`| Новый голос Breeze, названный по описанию.| BREEZE_VOICE  
`preview`| Аудиопревью созданного голоса.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BreezeVoiceDesign/ru.md)

* * *

**Source fingerprint (SHA-256):** `5b0ea4ccd03e442972a71ec839be7b755f569686400e472967a09a956de0982f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BreezeVoiceDesign.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BreezeVoiceDesign)

[Клонирование голоса Breeze](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceClone)[Breeze Voice Localize](https://docs.comfy.org/ru/built-in-nodes/BreezeVoiceLocalize)
