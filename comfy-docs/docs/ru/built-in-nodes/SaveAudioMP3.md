---
url: https://docs.comfy.org/ru/built-in-nodes/SaveAudioMP3/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u0430\u0443\u0434\u0438\u043e (MP3) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:02.915730+00:00
---

# Сохранить аудио (MP3) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveAudioMP3/

аудио

# Сохранить аудио (MP3) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SaveAudioMP3 сохраняет аудиоданные в виде MP3-файла.

Копировать страницуКопировать страницу

Узел SaveAudioMP3 сохраняет аудиоданные в виде MP3-файла. Он принимает аудиовход и экспортирует его в выходной каталог с настраиваемым именем файла и настройкой качества, автоматически обрабатывая именование файлов и преобразование в формат MP3. **Этот узел устарел и может быть удалён в будущих версиях.**

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Аудиоданные для сохранения в виде MP3-файла| AUDIO| Да| -  
`префикс_имени_файла`| Префикс для имени выходного файла (по умолчанию: “audio/ComfyUI”)| STRING| Нет| -  
`качество`| Настройка качества аудио для MP3-файла (по умолчанию: “V0”)| COMBO| Нет| `"V0"`  
`"128k"`  
`"320k"`  
`prompt`| Внутренние данные промпта, автоматически предоставляемые системой| PROMPT| Нет| -  
`extra_pnginfo`| Дополнительная информация PNG, автоматически предоставляемая системой| EXTRA_PNGINFO| Нет| -  
  
**Примечание:** Если входные данные `audio` имеют значение None (например, когда в исходном видео нет аудиодорожки), узел вызывает ValueError.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Аудиоданные, сохранённые в MP3-файл| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveAudioMP3/ru.md)

* * *

**Source fingerprint (SHA-256):** `7d3b439dfd7cb211dd6568f6b5124bb225909dcf0ae150addc4ca226d947a4f0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveAudioMP3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveAudioMP3)

[Сохранить аудио (расширенно)](https://docs.comfy.org/ru/built-in-nodes/SaveAudioAdvanced)[Сохранить аудио (Opus)](https://docs.comfy.org/ru/built-in-nodes/SaveAudioOpus)
