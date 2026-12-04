---
url: https://docs.comfy.org/ru/built-in-nodes/SaveAudioOpus/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u0430\u0443\u0434\u0438\u043e (Opus) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:02.968110+00:00
---

# Сохранить аудио (Opus) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveAudioOpus/

аудио

# Сохранить аудио (Opus) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SaveAudioOpus сохраняет аудиоданные в файл формата Opus, позволяя выбрать качество кодирования (битрейт) и префикс имени файла для экспортируемого файла.

Копировать страницуКопировать страницу

Узел SaveAudioOpus сохраняет аудиоданные в файл формата Opus, позволяя выбрать качество кодирования (битрейт) и префикс имени файла для экспортируемого файла. Этот узел устарел и может быть удалён в будущих версиях.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`audio`| Аудиоданные, которые нужно сохранить в файл Opus. Если значение равно None (например, когда в исходном видео нет звуковой дорожки), возникает ValueError.| AUDIO| Да| -  
`префикс_имени_файла`| Префикс, используемый для имени выходного файла (по умолчанию: “audio/ComfyUI”).| STRING| Нет| -  
`качество`| Битрейт, используемый для кодирования файла Opus; более высокие значения обеспечивают лучшее качество, но увеличивают размер файлов (по умолчанию: “128k”).| COMBO| Нет| `"64k"`  
`"96k"`  
`"128k"`  
`"192k"`  
`"320k"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Аудиоданные, которые были сохранены в файл Opus.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveAudioOpus/ru.md)

* * *

**Source fingerprint (SHA-256):** `a2f585f45299759738fa85f6b73f51680d4e86da57d3fc9c2236e66114fa3d6c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveAudioOpus.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveAudioOpus)

[Сохранить аудио (MP3)](https://docs.comfy.org/ru/built-in-nodes/SaveAudioMP3)[Разделить аудиоканалы](https://docs.comfy.org/ru/built-in-nodes/SplitAudioChannels)
