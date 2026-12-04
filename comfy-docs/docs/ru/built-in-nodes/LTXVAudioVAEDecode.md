---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAEDecode/
title: LTXV \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0430\u0443\u0434\u0438\u043e VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:32.812488+00:00
---

# LTXV Декодирование аудио VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAEDecode/

Ltxv

# LTXV Декодирование аудио VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXV Audio VAE Decode преобразует латентное представление аудио обратно в аудиоволновую форму.

Копировать страницуКопировать страницу

Узел LTXV Audio VAE Decode преобразует латентное представление аудио обратно в аудиоволновую форму. Для выполнения этого процесса декодирования используется специализированная модель Audio VAE, которая создаёт аудиовыход с соответствующей частотой дискретизации.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`samples`| Латентное представление, которое нужно декодировать.| LATENT| Да| N/A  
`audio_vae`| Модель Audio VAE, используемая для декодирования латентного представления.| VAE| Да| N/A  
  
**Примечание:** Если предоставленное латентное представление является вложенным (содержит несколько латентных представлений), узел автоматически использует последнее латентное представление в последовательности для декодирования.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`Audio`| Декодированная форма аудиоволны и связанная с ней частота дискретизации. Форма волны размещается на том же устройстве, что и входное латентное представление, а частота дискретизации определяется моделью Audio VAE.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVAudioVAEDecode/ru.md)

* * *

**Source fingerprint (SHA-256):** `fc94f3cb78ede86ada374444d613411cc9bb5849e5cdb8a24074babee50719b1`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVAudioVAEDecode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVAudioVAEDecode)

[Пустое латентное видео LTXV](https://docs.comfy.org/ru/built-in-nodes/EmptyLTXVLatentVideo)[LTXV Кодирование аудио VAE](https://docs.comfy.org/ru/built-in-nodes/LTXVAudioVAEEncode)
