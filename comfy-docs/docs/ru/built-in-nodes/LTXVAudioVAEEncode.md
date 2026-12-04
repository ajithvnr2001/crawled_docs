---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAEEncode/
title: LTXV \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0430\u0443\u0434\u0438\u043e VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:32.860689+00:00
---

# LTXV Кодирование аудио VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAEEncode/

Ltxv

# LTXV Кодирование аудио VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXV Audio VAE Encode принимает аудиовход и сжимает его в более компактное скрытое (латентное) представление с использованием указанной модели Audio VAE.

Копировать страницуКопировать страницу

Узел LTXV Audio VAE Encode принимает аудиовход и сжимает его в более компактное скрытое (латентное) представление с использованием указанной модели Audio VAE. Этот процесс необходим для генерации или обработки аудио в рамках рабочего процесса со скрытым пространством, поскольку он преобразует необработанные аудиоданные в формат, который другие узлы конвейера могут понимать и обрабатывать.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`audio`| Аудио для кодирования.| AUDIO| Да| -  
`audio_vae`| Модель Audio VAE, используемая для кодирования.| VAE| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`Audio Latent`| Сжатое скрытое (латентное) представление входного аудио. Выход включает скрытые сэмплы, частоту дискретизации модели VAE и идентификатор типа.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVAudioVAEEncode/ru.md)

* * *

**Source fingerprint (SHA-256):** `68f70e0f8048cd9ba723f52eefc93cc33564eb3e68c0cb9b677964dc99aecb97`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVAudioVAEEncode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVAudioVAEEncode)

[LTXV Декодирование аудио VAE](https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAEDecode)[Объединить AV-латент](https://docs.comfy.org/ru/built-in-nodes/LTXVConcatAVLatent)
