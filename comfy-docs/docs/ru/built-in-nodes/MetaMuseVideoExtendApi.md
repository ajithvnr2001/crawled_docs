---
url: https://docs.comfy.org/ru/built-in-nodes/MetaMuseVideoExtendApi/
title: \u0420\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u0438\u0435 \u0432\u0438\u0434\u0435\u043e Meta Muse - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:21.763990+00:00
---

# Расширение видео Meta Muse - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MetaMuseVideoExtendApi/

Meta

# Расширение видео Meta Muse - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Meta Muse Video Extend продолжает существующее видео по текстовому промпту с использованием модели Meta Muse Video.

Копировать страницуКопировать страницу

Meta Muse Video Extend продолжает существующее видео по текстовому промпту с использованием модели Meta Muse Video.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Используемая модель.| DYNAMIC_COMBO| Да| `"muse-video-2.0"`  
  
Выбор модели в списке отображает настройки, которые поддерживает эта модель. Единственная доступная модель — `muse-video-2.0`; её настройки перечислены ниже.

### Входы muse-video-2.0

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`video`| Видео для продления. Тарифицируется за каждую секунду входного видео.| VIDEO| Да| от 4 до 30 секунд  
`prompt`| Описывает, как продолжается видео (не менее 1 символа).| STRING| Да| Многострочный текст (не менее 1 символа)  
`ratio`| Соотношение сторон выходного видео.| COMBO| Да| `"16:9"`  
`"9:16"`  
`"4:3"`  
`"3:4"`  
`"1:1"`  
`"21:9"`  
`duration`| Длительность добавляемого видео в секундах (по умолчанию: 10).| INT| Да| от 4 до 30  
`seed`| Сид для определения, следует ли перезапускать узел; в API нет сида, поэтому фактические результаты недетерминированы независимо от этого значения (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Примечание:** Входное видео должно иметь частоту 24 fps, длительность не менее 4 секунд, размер не более 50 МБ в кодировке MP4 и один из следующих размеров: 1280x720, 720x1280, 960x720, 720x960, 720x720 или 1680x720. Промпт должен содержать не менее одного символа.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Продлённое видео со звуком.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MetaMuseVideoExtendApi/ru.md)

* * *

**Source fingerprint (SHA-256):** `8a770cf07270fb8e00b48470ff2f516434603cf9fafd0b3cfc57071cf89c05ef`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MetaMuseVideoExtendApi.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MetaMuseVideoExtendApi)

[Редактирование видео Meta Muse](https://docs.comfy.org/ru/built-in-nodes/MetaMuseVideoEditApi)[Viggle Video Remix](https://docs.comfy.org/ru/built-in-nodes/ViggleVideoRemixNode)
