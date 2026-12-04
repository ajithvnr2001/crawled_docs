---
url: https://docs.comfy.org/ru/built-in-nodes/TextEncodeQwenImageEdit/
title: \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0442\u0435\u043a\u0441\u0442\u0430 Qwen Image Edit - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:12.204983+00:00
---

# Кодирование текста Qwen Image Edit - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TextEncodeQwenImageEdit/

Qwen Image

# Кодирование текста Qwen Image Edit - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел TextEncodeQwenImageEdit преобразует текстовые промпты и опциональные изображения в данные conditioning для генерации или редактирования изображений.

Копировать страницуКопировать страницу

Узел TextEncodeQwenImageEdit преобразует текстовые промпты и опциональные изображения в данные conditioning для генерации или редактирования изображений. Он использует модель CLIP для токенизации входа и может опционально кодировать эталонные изображения с помощью VAE для создания эталонных латентных представлений. Если изображение предоставлено, оно автоматически масштабируется для сохранения согласованного масштаба обработки.

## Входы

Параметр| Описание| Тип данных| Требуется| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP, используемая для токенизации текста и изображений| CLIP| Да| -  
`промпт`| Текстовый промпт для генерации данных conditioning, поддерживает многострочный ввод и динамические промпты| STRING| Да| -  
`vae`| Необязательная модель VAE для кодирования эталонных изображений в латентные представления| VAE| Нет| -  
`изображение`| Необязательное входное изображение для эталонного использования или редактирования| IMAGE| Нет| -  
  
**Примечание:** Если изображение предоставлено, оно масштабируется так, чтобы общее количество пикселей оставалось близким к 1 048 576 (1024 × 1024), и используются только его RGB-каналы. Масштабированное изображение передаётся токенизатору CLIP вместе с промптом. Если указаны и `image`, и `vae`, узел также кодирует изображение в эталонные латентные представления и присоединяет их к выходу conditioning.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Данные conditioning, содержащие текстовые токены и опциональные эталонные латентные представления для генерации изображений| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TextEncodeQwenImageEdit/ru.md)

* * *

**Source fingerprint (SHA-256):** `ec6980a63eab0d6c95be3abea00b2bf3018d30a1267f0b39a21be29a3e9228fe`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TextEncodeQwenImageEdit.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TextEncodeQwenImageEdit)

[Кодирование текста Qwen Image 2.1](https://docs.comfy.org/ru/built-in-nodes/TextEncodeQwenImage21)[Кодирование текста Qwen Image Edit Plus](https://docs.comfy.org/ru/built-in-nodes/TextEncodeQwenImageEditPlus)
