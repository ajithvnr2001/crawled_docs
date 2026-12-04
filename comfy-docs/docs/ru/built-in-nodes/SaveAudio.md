---
url: https://docs.comfy.org/ru/built-in-nodes/SaveAudio/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:02.512217+00:00
---

# Сохранить аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveAudio/

аудио

# Сохранить аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел сохраняет аудиоданные в файл в формате FLAC.

Копировать страницуКопировать страницу

Этот узел сохраняет аудиоданные в файл в формате FLAC. Он принимает аудиовход и записывает его в выходной каталог с использованием указанного префикса имени файла, а также передаёт аудио на свой выход. Этот узел устарел, и его следует заменить текущим узлом Save Audio.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Аудиоданные для сохранения| AUDIO| Да| -  
`префикс_названия_файла`| Префикс имени выходного файла (по умолчанию: “audio/ComfyUI”)| STRING| Нет| -  
  
_Примечание: Параметры`prompt` и `extra_pnginfo` скрыты и автоматически обрабатываются системой._ Если на вход `audio` не поступают данные (например, когда в исходном видео нет аудиодорожки), узел вызывает ошибку, и файл не сохраняется.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Аудиоданные, которые были поданы на вход и переданы дальше после сохранения файла| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `6ac62d315f14213091cd179a05f0bbd51f1b1a5056bb5c06ca137d2b574d6017`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveAudio)

[Запись аудио](https://docs.comfy.org/ru/built-in-nodes/RecordAudio)[Сохранить аудио (расширенно)](https://docs.comfy.org/ru/built-in-nodes/SaveAudioAdvanced)
