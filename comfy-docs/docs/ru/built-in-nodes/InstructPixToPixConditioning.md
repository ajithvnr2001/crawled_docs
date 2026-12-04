---
url: https://docs.comfy.org/ru/built-in-nodes/InstructPixToPixConditioning/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 PixToPix - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.635391+00:00
---

# Кондиционирование PixToPix - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/InstructPixToPixConditioning/

Instructpix2pix

# Кондиционирование PixToPix - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел InstructPixToPixConditioning подготавливает данные conditioning для редактирования изображений InstructPix2Pix

Копировать страницуКопировать страницу

Узел InstructPixToPixConditioning подготавливает данные conditioning для редактирования изображений InstructPix2Pix, объединяя положительные и отрицательные текстовые промпты с данными изображения. Он кодирует входное изображение через VAE в латентное представление и прикрепляет этот латент к положительному и отрицательному conditioning, а также возвращает соответствующий пустой латент. Размеры изображения автоматически обрезаются до значений, кратных 8 пикселям, чтобы VAE мог их обработать.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`положительный`| Данные положительного conditioning, содержащие текстовые промпты и настройки для желаемых характеристик изображения| CONDITIONING| Да| -  
`отрицательный`| Данные отрицательного conditioning, содержащие текстовые промпты и настройки для нежелательных характеристик изображения| CONDITIONING| Да| -  
`vae`| Модель VAE, используемая для кодирования входных изображений в латентные представления| VAE| Да| -  
`пиксели`| Входное изображение для обработки и кодирования в латентное пространство| IMAGE| Да| -  
  
**Примечание:** Размеры входного изображения автоматически корректируются путём центральной обрезки до значений, кратных 8 пикселям, как по ширине, так и по высоте, чтобы обеспечить совместимость с процессом кодирования VAE.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Данные положительного conditioning с прикреплённым латентом закодированного изображения как `concat_latent_image`| CONDITIONING  
`negative`| Данные отрицательного conditioning с прикреплённым латентом закодированного изображения как `concat_latent_image`| CONDITIONING  
`latent`| Латентный тензор из нулей с теми же размерами, что и закодированное изображение| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/InstructPixToPixConditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `e9a5a05cdeafe9337ca2033111f1ad4f7314fa33d71a4764f62919857efc79f4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/InstructPixToPixConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/InstructPixToPixConditioning)

[TextEncodeHunyuanVideo_ImageToVideo](https://docs.comfy.org/ru/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo)[TextEncodeJoyImageEdit](https://docs.comfy.org/ru/built-in-nodes/TextEncodeJoyImageEdit)
