---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVEmptyLatentAudio/
title: \u041f\u0443\u0441\u0442\u043e\u0435 \u043b\u0430\u0442\u0435\u043d\u0442\u043d\u043e\u0435 \u0430\u0443\u0434\u0438\u043e LTXV - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:33.393659+00:00
---

# Пустое латентное аудио LTXV - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVEmptyLatentAudio/

Ltxv

# Пустое латентное аудио LTXV - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXV Empty Latent Audio создаёт пакет пустых (заполненных нулями) латентных аудиотензоров.

Копировать страницуКопировать страницу

Узел LTXV Empty Latent Audio создаёт пакет пустых (заполненных нулями) латентных аудиотензоров. Он считывает конфигурацию подключённой модели Audio VAE, чтобы определить правильные размерности латентного пространства, такие как количество каналов и частотных бинов, и вычисляет, сколько аудиолатентов требуется, исходя из количества кадров и частоты кадров. Полученный пустой латент можно использовать в качестве отправной точки для рабочих процессов генерации или обработки аудио.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`frames_number`| Количество кадров. Значение по умолчанию — 97.| INT| Да| 1 до 1000  
`frame_rate`| Количество кадров в секунду. Значение по умолчанию — 25.0. Этот вход принимает значения FLOAT или INT.| FLOAT| Да| 1.0 до 1000.0  
`batch_size`| Количество латентных аудиосэмплов в пакете. Значение по умолчанию — 1.| INT| Да| 1 до 4096  
`audio_vae`| Модель Audio VAE, из которой берётся конфигурация. Отображается как “Audio VAE”.| VAE| Да| N/A  
  
**Примечание:** Вход `audio_vae` является обязательным. Узел выдаёт ошибку, если он не указан.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`Latent`| Пустой латентный аудиотензор с формой (batch_size, z_channels, num_audio_latents, audio_freq), где количество каналов и частотные бины берутся из Audio VAE, а количество аудиолатентов вычисляется из `frames_number` и `frame_rate`. Выход также содержит поле `type` со значением “audio”.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVEmptyLatentAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `3ac1bf17ebdba7c3a73bdd795f561b7bee31798d8a1efc11b972db1944f873a4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVEmptyLatentAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVEmptyLatentAudio)

[Объединить AV-латент](https://docs.comfy.org/ru/built-in-nodes/LTXVConcatAVLatent)[LTXV Заморозить латент](https://docs.comfy.org/ru/built-in-nodes/LTXVFreezeLatent)
