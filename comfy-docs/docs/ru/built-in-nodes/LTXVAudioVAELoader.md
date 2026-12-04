---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAELoader/
title: LTXV \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a \u0430\u0443\u0434\u0438\u043e VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:32.963833+00:00
---

# LTXV Загрузчик аудио VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAELoader/

Loaders

# LTXV Загрузчик аудио VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXV Audio VAE Loader загружает предварительно обученную модель аудио-вариационного автоэнкодера (VAE) из файла контрольной точки.

Копировать страницуКопировать страницу

Узел LTXV Audio VAE Loader загружает предварительно обученную модель аудио-вариационного автоэнкодера (VAE) из файла контрольной точки. Он читает указанную контрольную точку, сохраняет веса audio VAE и вокодера и подготавливает модель для использования в рабочих процессах генерации или обработки аудио в ComfyUI.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ckpt_name`| Контрольная точка audio VAE для загрузки. Это раскрывающийся список, заполняемый всеми файлами, найденными в вашем каталоге `checkpoints` ComfyUI.| COMBO| Да| Все файлы в папке `checkpoints`. Список формируется во время выполнения.  
  
Выбранный файл должен быть допустимой контрольной точкой LTXV audio VAE. Узел сохраняет из файла только веса audio VAE и вокодера и выдаёт ошибку, если загруженная модель не является допустимой VAE.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`Audio VAE`| Загруженная модель аудио-вариационного автоэнкодера, готовая к подключению к другим узлам обработки аудио.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVAudioVAELoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `c91956645a9de0b8f56191f6c0c6bef43f13724ba59078ec9a885168bf2650e8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVAudioVAELoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVAudioVAELoader)

[LTXV Загрузчик аудио-текстового энкодера](https://docs.comfy.org/ru/built-in-nodes/LTXAVTextEncoderLoader)[ModelPatchLoader](https://docs.comfy.org/ru/built-in-nodes/ModelPatchLoader)
