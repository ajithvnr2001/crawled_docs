---
url: https://docs.comfy.org/ru/built-in-nodes/Flux3MaxTextToVideoNode/
title: FLUX 3 Max: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:21.266865+00:00
---

# FLUX 3 Max: текст в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Flux3MaxTextToVideoNode/

Video

# FLUX 3 Max: текст в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

FLUX 3 Max Text to Video генерирует видео с синхронизированным аудио из текстового промпта.

Копировать страницуКопировать страницу

FLUX 3 Max Text to Video генерирует видео с синхронизированным аудио из текстового промпта. Промпт интерпретируется и расширяется FLUX 3 Max перед рендерингом; узел ждёт завершения рендеринга и возвращает готовый клип.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`запрос`| Что должен показывать клип, простым языком. Для многослойного аудио описывайте окружающие звуки, музыку и речь отдельно (по умолчанию: пусто).| STRING| Да| Многострочный текст  
`aspect_ratio`| Соотношение сторон выходного видео. `"auto"` соответствует 16:9 для текстовых промптов (по умолчанию: `"auto"`).| COMBO| Да| `"auto"`  
`"21:9"`  
`"2:1"`  
`"16:9"`  
`"4:3"`  
`"1:1"`  
`"3:4"`  
`"9:16"`  
`duration`| Длительность клипа в секундах (по умолчанию: `"5"`).| COMBO| Да| `"5"`  
`"6"`  
`"7"`  
`"8"`  
`"9"`  
`"10"`  
`"11"`  
`"12"`  
`"13"`  
`"14"`  
`"15"`  
`"16"`  
`"17"`  
`"18"`  
`"19"`  
`"20"`  
`resolution`| Разрешение выходного видео (по умолчанию: `"720p"`).| COMBO| Да| `"720p"`  
`"1080p"`  
`reasoning_level`| Насколько глубоко модель анализирует и расширяет промпт перед генерацией. `"high"` занимает больше времени; цена та же (по умолчанию: `"high"`).| COMBO| Да| `"low"`  
`"high"`  
`generate_audio`| Генерировать синхронизированное аудио. При выключении создаётся видео без аудиодорожки (по умолчанию: true).| BOOLEAN| Да| `true`  
`false`  
`seed`| Сид, управляющий повторным запуском узла. Результаты недетерминированы независимо от этого значения (по умолчанию: 42).| INT| Да| 0 до 2147483646  
  
Примечание: `prompt` должен содержать хотя бы один символ. Отображаемая цена основана на `resolution` и `duration`: 720p стоит $0.060775 в секунду, а 1080p — $0.103675 в секунду до 7 ноября 2026 года; после этой даты — $0.2431 и $0.4147 в секунду соответственно. Общая ориентировочная стоимость клипа отображается в интерфейсе.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Сгенерированный видеоклип с синхронизированным аудио, когда `generate_audio` включён.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Flux3MaxTextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `6dcb11e7aa7f1592169ede449c4092740db43e635501205eba02a066f03a967f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Flux3MaxTextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Flux3MaxTextToVideoNode)

[FLUX 3 Max: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/Flux3MaxImageToVideoNode)[LTX Video AlphaGen](https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoAlphaGen)
