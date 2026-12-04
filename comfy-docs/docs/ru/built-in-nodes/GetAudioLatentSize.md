---
url: https://docs.comfy.org/ru/built-in-nodes/GetAudioLatentSize/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c \u0440\u0430\u0437\u043c\u0435\u0440 \u0430\u0443\u0434\u0438\u043e-\u043b\u0430\u0442\u0435\u043d\u0442\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.260440+00:00
---

# Получить размер аудио-латента - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GetAudioLatentSize/

Latent

# Получить размер аудио-латента - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Считывает аудиолатент и возвращает его длину, количество аудиоканалов и размер пакета

Копировать страницуКопировать страницу

Считывает аудиолатент и возвращает его длину, количество аудиоканалов и размер пакета, чтобы эти значения можно было повторно использовать без декодирования аудио. Используйте его, чтобы задать размер шумовых масок или согласовать длину аудио и видео перед сэмплированием. Измеренные значения также отображаются на самом узле.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`латент`| Аудио- или аудио/видеолатент для проверки. Если латент содержит несколько потоков, измеряется аудиопоток.| LATENT| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`length`| Длина аудиолатента, в латентных ячейках, а не в аудиосэмплах.| INT  
`audio_channels`| Количество аудиоканалов. Латенты без размерности аудиоканалов сообщают об одном канале.| INT  
`batch_size`| Количество латентов в пакете.| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetAudioLatentSize/ru.md)

* * *

**Source fingerprint (SHA-256):** `82bac0636a070d14a8845c3f4a5e73359c1d943ce223be3b93212ef25d44b1a8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GetAudioLatentSize.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GetAudioLatentSize)

[Пустое латентное изображение](https://docs.comfy.org/ru/built-in-nodes/EmptyLatentImage)[Составной латент](https://docs.comfy.org/ru/built-in-nodes/LatentComposite)
