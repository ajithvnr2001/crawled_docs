---
url: https://docs.comfy.org/ru/built-in-nodes/AudioEncoderLoader/
title: \u0410\u0443\u0434\u0438\u043e\u044d\u043d\u043a\u043e\u0434\u0435\u0440 - \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.845590+00:00
---

# Аудиоэнкодер - Загрузчик - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AudioEncoderLoader/

Loaders

# Аудиоэнкодер - Загрузчик - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел AudioEncoderLoader загружает модель аудиоэнкодера из файла, хранящегося в папке audioencoders.

Копировать страницуКопировать страницу

## Обзор

Узел AudioEncoderLoader загружает модель аудиоэнкодера из файла, хранящегося в папке `audio_encoders`. Он принимает имя файла модели аудиоэнкодера в качестве входных данных и возвращает загруженную модель, которую затем можно использовать для задач обработки аудио в рабочем процессе. Если выбранный файл не содержит допустимую модель аудиоэнкодера, узел выдаёт ошибку.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`имя_аудио_энкодера`| Выбирает, какой файл модели аудиоэнкодера загрузить из папки `audio_encoders`| COMBO| Да| Список доступных файлов аудиоэнкодеров в папке `audio_encoders`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio_encoder`| Загруженная модель аудиоэнкодера, готовая к использованию в рабочих процессах обработки аудио| AUDIO_ENCODER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AudioEncoderLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `780d0c7fcf571e5ef02d273791e5d2e894baa6d5900d845ed65e9ce669769f7e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AudioEncoderLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AudioEncoderLoader)

[Latent-апскейл MiniMax H3 с моделью](https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3LatentUpscaleWithModel)[Загрузить сheckpoint с конфигурацией (УСТАРЕЛО)](https://docs.comfy.org/ru/built-in-nodes/CheckpointLoader)
