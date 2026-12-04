---
url: https://docs.comfy.org/ru/built-in-nodes/VAEDecode/
title: \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u0442\u044c VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:17.367043+00:00
---

# Декодировать VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VAEDecode/

Latent

# Декодировать VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VAEDecode предназначен для декодирования латентных представлений в изображения с помощью заданного вариационного автоэнкодера (VAE).

Копировать страницуКопировать страницу

Узел VAEDecode предназначен для декодирования латентных представлений в изображения с помощью заданного вариационного автоэнкодера (VAE). Его цель — создание изображений из сжатых представлений данных, что позволяет восстанавливать изображения из их кодировок в латентном пространстве.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`образцы`| Параметр ‘samples’ представляет собой латентные представления, подлежащие декодированию в изображения. Он критически важен для процесса декодирования, так как содержит сжатые данные, из которых восстанавливаются изображения.| `LATENT`  
`vae`| Параметр ‘vae’ задает модель вариационного автоэнкодера, используемую для декодирования латентных представлений в изображения. Он определяет механизм декодирования и качество восстанавливаемых изображений.| VAE  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`image`| На выходе получается изображение, восстановленное из предоставленного латентного представления с помощью указанной модели VAE.| `IMAGE`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAEDecode/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VAEDecode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VAEDecode)

[TrimVideoLatent](https://docs.comfy.org/ru/built-in-nodes/TrimVideoLatent)[Декодировать аудио VAE](https://docs.comfy.org/ru/built-in-nodes/VAEDecodeAudio)
