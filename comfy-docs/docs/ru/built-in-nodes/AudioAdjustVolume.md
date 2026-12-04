---
url: https://docs.comfy.org/ru/built-in-nodes/AudioAdjustVolume/
title: \u0410\u0443\u0434\u0438\u043e - \u041d\u0430\u0441\u0442\u0440\u043e\u0438\u0442\u044c \u0433\u0440\u043e\u043c\u043a\u043e\u0441\u0442\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.468817+00:00
---

# Аудио - Настроить громкость - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AudioAdjustVolume/

аудио

# Аудио - Настроить громкость - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел AudioAdjustVolume изменяет громкость аудио путем применения регулировки усиления в децибелах (дБ).

Копировать страницуКопировать страницу

Узел AudioAdjustVolume изменяет громкость аудио путем применения регулировки усиления в децибелах (дБ). Он принимает аудиовход и применяет коэффициент усиления на основе указанного уровня громкости, где положительные значения увеличивают громкость, а отрицательные — уменьшают. Узел возвращает модифицированное аудио с той же частотой дискретизации, что и исходное.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Аудиовход для обработки| AUDIO| Да| -  
`громкость`| Регулировка громкости в децибелах (дБ). 0 = без изменений, +6 = удвоение, -6 = уменьшение вдвое и т.д. (по умолчанию: 1)| INT| Да| от -100 до 100  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`аудио`| Обработанное аудио с отрегулированным уровнем громкости| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AudioAdjustVolume/ru.md)

* * *

**Source fingerprint (SHA-256):** `0436765680671551239f7a89b575cdfb22590fbe662bdfe5da01bd1cd5c496ed`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AudioAdjustVolume.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AudioAdjustVolume)

[Comfy Cloud MiniMax Music 3: текст в аудио [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode)[Аудио - Конкатенация](https://docs.comfy.org/ru/built-in-nodes/AudioConcat)
