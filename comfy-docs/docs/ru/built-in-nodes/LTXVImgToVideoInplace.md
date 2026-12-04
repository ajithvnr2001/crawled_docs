---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVImgToVideoInplace/
title: LTXVImgToVideoInplace - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:33.447937+00:00
---

# LTXVImgToVideoInplace - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVImgToVideoInplace/

Ltxv

# LTXVImgToVideoInplace - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

LTXVImgToVideoInplace кодирует входное изображение в латентное пространство и помещает закодированные кадры в начало существующего латентного видео.

Копировать страницуКопировать страницу

LTXVImgToVideoInplace кодирует входное изображение в латентное пространство и помещает закодированные кадры в начало существующего латентного видео. Значение `strength` управляет тем, насколько сильно закодированное изображение влияет на начальные кадры, а когда включён `bypass`, входной латент возвращается без изменений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`vae`| Модель VAE, используемая для кодирования входного изображения в латентное пространство.| VAE| Да| -  
`изображение`| Входное изображение, которое будет закодировано и использовано для управления латентным видео.| IMAGE| Да| -  
`latent`| Целевое латентное представление видео, которое будет изменено.| LATENT| Да| -  
`интенсивность`| Управляет тем, насколько сильно закодированное изображение влияет на начальные кадры латента. Значение 1.0 полностью обусловливает начальные кадры закодированным изображением, а более низкие значения влияют слабее. Маска шума для начальных кадров устанавливается равной `1.0 - strength`. (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 1.0  
`обход`| Отключает обусловливание. Когда включён, узел возвращает входной латент без изменений. (по умолчанию: False)| BOOLEAN| Да| True или False  
  
**Примечание:** Изображение `image` будет автоматически масштабировано до пространственных размеров, требуемых моделью `vae` для кодирования, на основе ширины и высоты входного латента `latent`. При кодировании используются только RGB-каналы изображения `image`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`latent`| Результирующее латентное представление видео. Когда обходной режим отключён, оно содержит обновлённые `samples` и `noise_mask`, применяющий силу обусловливания к начальным кадрам. Когда обходной режим включён, возвращается входной латент без изменений.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVImgToVideoInplace/ru.md)

* * *

**Source fingerprint (SHA-256):** `69faa4b2e7b0fedeee531dc5a8809e23a79c9ce03e9760afb865160594fef30d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVImgToVideoInplace.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVImgToVideoInplace)

[LTXVImgToVideo](https://docs.comfy.org/ru/built-in-nodes/LTXVImgToVideo)[LTXV Reference Audio (ID-LoRA)](https://docs.comfy.org/ru/built-in-nodes/LTXVReferenceAudio)
