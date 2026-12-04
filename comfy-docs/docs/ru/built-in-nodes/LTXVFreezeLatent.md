---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVFreezeLatent/
title: LTXV \u0417\u0430\u043c\u043e\u0440\u043e\u0437\u0438\u0442\u044c \u043b\u0430\u0442\u0435\u043d\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:33.495661+00:00
---

# LTXV Заморозить латент - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVFreezeLatent/

Ltxv

# LTXV Заморозить латент - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXV Freeze Latent устанавливает маску шума латента в ноль, что сохраняет этот латент чистым и неизменным во время сэмплирования.

Копировать страницуКопировать страницу

Узел LTXV Freeze Latent устанавливает маску шума латента в ноль, что сохраняет этот латент чистым и неизменным во время сэмплирования. Он работает как с видео-, так и с аудиолатентами, поэтому латент можно заморозить перед его конкатенацией с другими или когда его вообще не нужно денойзить.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`latent`| Видео- или аудиолатент для заморозки. Аудио имеет размерность 4D; видео — 5D.| LATENT| Да| N/A  
  
### Ограничения

  * Латент должен содержать обычный тензор. Конкатенированный аудио-видеолатент не принимается; его сначала нужно разделить с помощью узла Separate AV Latent.
  * Поддерживаются только 4D-латенты (аудио) и 5D-латенты (видео). Любая другая форма вызывает ошибку.
  * Генерируемая маска шума создаётся из нулей на том же устройстве, что и входной тензор. Для видеолатентов маска имеет форму (batch, 1, frames, 1, 1); для аудиолатентов — форму (batch, 1, frames, 1).



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`latent`| Входной латент с добавленной маской шума из нулей, поэтому во время сэмплирования он остаётся чистым.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVFreezeLatent/ru.md)

* * *

**Source fingerprint (SHA-256):** `d5d228687f0a124644323c0448dcce53ed6eb2224d3f44d1756079b2a71539ca`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVFreezeLatent.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVFreezeLatent)

[Пустое латентное аудио LTXV](https://docs.comfy.org/ru/built-in-nodes/LTXVEmptyLatentAudio)[LTXVLatentUpsampler](https://docs.comfy.org/ru/built-in-nodes/LTXVLatentUpsampler)
