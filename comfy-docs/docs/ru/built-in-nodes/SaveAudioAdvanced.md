---
url: https://docs.comfy.org/ru/built-in-nodes/SaveAudioAdvanced/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u0430\u0443\u0434\u0438\u043e (\u0440\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u043d\u043e) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:02.562944+00:00
---

# Сохранить аудио (расширенно) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveAudioAdvanced/

аудио

# Сохранить аудио (расширенно) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Сохраняет входное аудио в ваш каталог вывода ComfyUI.

Копировать страницуКопировать страницу

Сохраняет входное аудио в ваш каталог вывода ComfyUI. Этот узел позволяет экспортировать аудио в различных форматах, включая FLAC, MP3 и Opus, с настраиваемыми параметрами качества.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`audio`| Аудио для сохранения.| AUDIO| Да| -  
`filename_prefix`| Префикс для сохраняемого файла. Может содержать токены форматирования, такие как %date:yyyy-MM-dd%. (по умолчанию: “audio/ComfyUI”)| STRING| Да| -  
`format`| Формат файла, в котором сохраняется аудио.| DYNAMIC_COMBO| Да| ”flac"  
"mp3"  
"opus”  
  
### Входы MP3

Когда выбран формат “mp3”, становится доступна следующая настройка.

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`quality`| Качество кодирования выходного файла MP3. (по умолчанию: “V0”)| COMBO| Нет| ”V0"  
"128k"  
"320k”  
  
### Входы Opus

Когда выбран формат “opus”, становится доступна следующая настройка.

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`quality`| Качество кодирования выходного файла Opus. (по умолчанию: “128k”)| COMBO| Нет| ”64k"  
"96k"  
"128k"  
"192k"  
"320k”  
  
Примечание: настройка `quality` доступна только при выборе соответствующего формата. Если выбран формат “flac”, дополнительная настройка качества недоступна.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`аудио`| Входное аудио, переданное без изменений после сохранения.| AUDIO  
  
Узел также возвращает информацию пользовательского интерфейса, содержащую информацию о сохраненном аудиофайле.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveAudioAdvanced/ru.md)

* * *

**Source fingerprint (SHA-256):** `5f3af49670b485bbd31f0ed0c5667c12e9b9b23014cadcf64442a486255d0e6d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveAudioAdvanced.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveAudioAdvanced)

[Сохранить аудио](https://docs.comfy.org/ru/built-in-nodes/SaveAudio)[Сохранить аудио (MP3)](https://docs.comfy.org/ru/built-in-nodes/SaveAudioMP3)
